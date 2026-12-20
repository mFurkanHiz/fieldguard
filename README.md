# FieldGuard

[![CI](https://github.com/mFurkanHiz/fieldguard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mFurkanHiz/fieldguard/actions/workflows/ci.yml)
[![FieldGuard on NuGet](https://img.shields.io/nuget/v/FieldGuard?label=FieldGuard)](https://www.nuget.org/packages/FieldGuard)
[![FieldGuard.EntityFrameworkCore on NuGet](https://img.shields.io/nuget/v/FieldGuard.EntityFrameworkCore?label=FieldGuard.EntityFrameworkCore)](https://www.nuget.org/packages/FieldGuard.EntityFrameworkCore)
[![License: MIT](https://img.shields.io/github/license/mFurkanHiz/fieldguard)](https://github.com/mFurkanHiz/fieldguard/blob/main/LICENSE)

Field-level encryption for .NET: encrypt individual values or database columns with
AES-256-GCM, and rotate keys without rewriting the table.

```csharp
modelBuilder.Entity<Customer>()
    .Property(c => c.NationalId)
    .IsEncrypted(cipher);
```

The entity keeps a plain `string NationalId`, application code reads and writes it as text,
and the column holds ciphertext.

## When to use it

Use FieldGuard when a few columns hold sensitive values (national id numbers, phone numbers,
notes, tokens) and they should not be readable by anyone who can read the database, a backup
or a log of SQL traffic. Encrypting a column sounds simple, but a real deployment also has to
answer three questions:

- **What happens when the key has to change?** The table already holds values written with
  the old key.
- **How is a modified value detected?** With an unauthenticated mode such as AES-CBC, edited
  bytes decrypt to different text without any error.
- **How does the format change later?** Values written today must stay readable by future
  versions.

FieldGuard is a small library that answers those questions on top of .NET's own `AesGcm`.

### Features

- **AES-256-GCM** from `System.Security.Cryptography`: encryption and integrity checking in one
  step. No custom cryptography.
- **Key rotation through a key ring:** new values use the active key, values written with older
  keys keep decrypting.
- **Tamper detection:** a modified value throws `TamperedPayloadException` instead of returning
  wrong data.
- **Versioned payload format,** so a later release can change the algorithm and still read
  existing data.
- **Clear errors** for missing keys, truncated values and text that was never encrypted.
- **EF Core integration** with one call per property: `IsEncrypted(cipher)`.
- **No dependencies** in the core package.

## Install

```
dotnet add package FieldGuard
dotnet add package FieldGuard.EntityFrameworkCore
```

| Package | Use it for |
|---|---|
| `FieldGuard` | Encrypting and decrypting values in any .NET code. No dependencies. |
| `FieldGuard.EntityFrameworkCore` | Marking EF Core properties as encrypted. Brings in `FieldGuard`. |

Install only `FieldGuard` if you do not use EF Core.

## Quick start

**1. Create a key.** A key is 32 random bytes. Generate one once and store it as Base64 in your
secret store:

```csharp
using System.Security.Cryptography;

Console.WriteLine(Convert.ToBase64String(RandomNumberGenerator.GetBytes(32)));
```

**2. Encrypt and decrypt.**

```csharp
using FieldGuard;

var key = EncryptionKey.FromBase64("2026-01", base64KeyFromYourSecretStore);
var cipher = new FieldCipher(new KeyRing(key));

string? stored = cipher.Encrypt("12345678901");   // Base64 payload, different on every call
string? value  = cipher.Decrypt(stored);          // "12345678901"
```

The first argument of `FromBase64` is the key id. It is written into every payload, so choose
something that identifies the key, such as the date it was created.

## Using it with EF Core

Register one cipher for the application and give it to the `DbContext`:

```csharp
using FieldGuard;
using FieldGuard.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

// Program.cs
var key = EncryptionKey.FromBase64("2026-01", builder.Configuration["Encryption:Key"]!);
builder.Services.AddSingleton<IFieldCipher>(new FieldCipher(new KeyRing(key)));
builder.Services.AddDbContext<CustomerContext>(options => options.UseSqlServer(connectionString));

public class CustomerContext : DbContext
{
    private readonly IFieldCipher _cipher;

    public CustomerContext(DbContextOptions<CustomerContext> options, IFieldCipher cipher)
        : base(options) => _cipher = cipher;

    public DbSet<Customer> Customers => Set<Customer>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Customer>().Property(c => c.NationalId).IsEncrypted(_cipher);
        modelBuilder.Entity<Customer>().Property(c => c.Notes).IsEncrypted(_cipher);  // string? works too
    }
}
```

Things to know:

- **Only `string` and `string?` properties** can be marked. Any other type throws
  `NotSupportedException` when the model is built.
- **`null` stays `null`** in the database, and an empty string stays empty. Neither is encrypted.
- **Make the column wide enough.** The stored value is the Base64 form of
  `30 bytes + key id + plaintext (UTF-8)`. An 11-digit id with the key id `2026-01` becomes 64
  characters, so a `nvarchar(20)` column will not fit it.
- **One cipher per application.** EF Core builds the model once per `DbContext` type and caches
  it, so the cipher used the first time is the one used for the rest of the process. Register
  it as a singleton, and restart the application after changing the key ring. Different keys
  per tenant through the same context type are not supported.

## Key rotation

Every payload carries the id of the key that wrote it. A key ring has one **active** key for
writing and any number of **retired** keys kept for reading:

```csharp
var ring = new KeyRing(
    activeKey:   EncryptionKey.FromBase64("2027-01", newKey),   // new values use this
    retiredKeys: EncryptionKey.FromBase64("2026-01", oldKey));  // old values stay readable
```

To rotate:

1. Generate a new key and make it the active key.
2. Keep the old key on the ring as a retired key, then deploy (restart) the application.
3. Values move to the new key whenever they are written again. To move the rest, run a job that
   re-writes them (see below).
4. Remove the old key only when no value uses it any more.

No schema change is needed. If several instances of the application run at the same time (for
example during a rolling deployment), split step 1 into two deployments: first add the new key
as a retired key everywhere, then make it active. Otherwise an instance that still has the old
ring cannot read values written by an instance that already has the new one.

If a key is removed too early, reading a value written with it throws `UnknownKeyException`,
and its `KeyId` property names the missing key.

**Re-encrypting existing rows with EF Core.** EF Core only writes properties that changed, so
loading and saving an entity does not re-encrypt it. Mark the property as modified to force it:

```csharp
foreach (var customer in db.Customers)
{
    db.Entry(customer).Property(c => c.NationalId).IsModified = true;
    db.Entry(customer).Property(c => c.Notes).IsModified = true;   // every encrypted property
}
db.SaveChanges();
```

For a large table, do this in batches. Without EF Core, the same step is
`cipher.Encrypt(cipher.Decrypt(stored))`.

## Errors

Errors found while decrypting derive from `FieldGuardException`:

| Exception | When |
|---|---|
| `TamperedPayloadException` | The value was modified after it was written, or it was encrypted with different key material under the same key id. |
| `UnknownKeyException` | The value names a key id that is not on the ring. `KeyId` says which one. |
| `InvalidPayloadException` | The value is not Base64, is truncated, or has an unsupported format version, so it was not written by this version of FieldGuard. |

Invalid keys (not 32 bytes, missing id, invalid Base64, duplicate ids on a ring) throw
`ArgumentException` when the key or ring is created.

## Encrypting bytes and other types

`IFieldCipher` also works on raw bytes:

```csharp
byte[] payload = cipher.EncryptBytes(data);
byte[] original = cipher.DecryptBytes(payload);
```

Numbers and dates have to be converted to a string (or to bytes) first. This loses the
database column type, see the limitations below.

## How it works

### Payload format

```
version (1) | key id length (1) | key id (n) | nonce (12) | tag (16) | ciphertext
```

`Encrypt` returns this as Base64 for a text column; `EncryptBytes` returns the raw bytes.

### Design decisions

- **AES-256-GCM, not CBC.** GCM authenticates as well as encrypts. The 16-byte tag is what makes
  a modified value fail loudly instead of decrypting to something else.
- **A random nonce for every value.** Encrypting the same text twice gives two different
  payloads, so nobody can tell which rows share a value by looking at the table. Reusing a
  nonce with the same key is what breaks GCM, so it is never derived from the data.
- **A version byte.** Version 1 is the only format today. The byte lets a future version change
  the algorithm and still read everything version 1 wrote.

### What it is not

- **Not a new cipher.** All cryptography is `System.Security.Cryptography.AesGcm` from the .NET
  runtime. FieldGuard defines the format, manages the key ring and picks the defaults.
- **Not a key manager.** Loading keys is up to the application. In production they should come
  from a secret store such as Azure Key Vault or AWS KMS, not from `appsettings.json`.

## Known limitations

- **Encrypted columns cannot be queried in SQL.** `WHERE NationalId = ...`, `LIKE` and indexes
  do not work, because every payload is different. Such a query does not fail, it just finds
  nothing. To look values up, add a separate "blind index" column holding an HMAC of the
  normalised value and search on that. FieldGuard does not provide this.
- **No deterministic mode, on purpose.** It would make the column searchable, but it would also
  show which rows share a value, which for a column like a national id is most of what
  encryption is meant to hide.
- **No sorting or range filters** on encrypted columns in SQL.
- **Strings only in EF Core.** Other types need a conversion to text, which loses the column
  type.
- **Keys are not wiped from memory.** Key material is held in a managed byte array. If your
  threat model includes reading process memory, this library is not enough on its own.

## Requirements

- .NET 8 or later. The packages target `net8.0` and `net10.0`.
- A platform where `System.Security.Cryptography.AesGcm` is supported. It is not available in
  browser WebAssembly.
- `FieldGuard.EntityFrameworkCore` depends on `Microsoft.EntityFrameworkCore` 8.0.8 or later on
  `net8.0`, and on 10.0.0 or later on `net10.0`. It is tested with EF Core 8 and EF Core 10 on
  SQLite.
  It uses a standard value converter, so it is not tied to a specific database provider.

## Tests

```
dotnet test
```

The test suite focuses on failure cases as much as round trips: a modified ciphertext, a
modified nonce, a truncated payload, a key that is not on the ring, text that was never
encrypted, and a value written before a rotation being read after it. The EF Core tests run
against a real SQLite database rather than the in-memory provider, so they check what is
actually stored in the column.

## Links

- [Source code](https://github.com/mFurkanHiz/fieldguard)
- [Changelog](https://github.com/mFurkanHiz/fieldguard/blob/main/CHANGELOG.md)
- [Issues](https://github.com/mFurkanHiz/fieldguard/issues): bug reports and questions are welcome.

## License

MIT. See [LICENSE](https://github.com/mFurkanHiz/fieldguard/blob/main/LICENSE).
