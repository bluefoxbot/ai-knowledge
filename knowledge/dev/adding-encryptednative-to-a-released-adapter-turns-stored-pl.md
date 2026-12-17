---
tags: [encryptednative, security, migration, updateconfig]
applies_to: "js-controller >= 3.2"
verified: 2026-12-17
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# Adding encryptedNative to a released adapter turns stored plain-text passwords into garbage

## What happens

An adapter stored a secret as plain text in `native` and adds it to `encryptedNative` (and `protectedNative`) in a new version, as the repository checker asks (W1073, W1074). After the update every existing installation fails to log in:

- On upgrade, `setupUpload` only copies the new `protectedNative` and `encryptedNative` lists into the adapter and instance objects. The values in `native` stay as they are; nothing is encrypted.
- On start, the adapter decrypts every attribute of `encryptedNative` into `this.config`. `decrypt()` treats a value without the prefix `$/aes-192-cbc:` as the legacy format and runs `decryptLegacy()`, an XOR with the system secret. No error is thrown: `this.config.password` is simply garbage.

The user has to enter the password again, unless the adapter migrates the stored value itself.

## Migration in the adapter

At start, before the secret is used, read the own instance object. A non-empty string without the prefix is plain text: use it, and store it encrypted with `updateConfig()`.

```ts
const ENCRYPTED_PREFIX = '$/aes-192-cbc:';

private async migratePassword(): Promise<void> {
    const instance = await this.getForeignObjectAsync(`system.adapter.${this.namespace}`);
    const stored: unknown = instance?.native?.password;
    if (typeof stored !== 'string' || !stored || stored.startsWith(ENCRYPTED_PREFIX)) {
        return;
    }
    const systemConfig = await this.getForeignObjectAsync('system.config');
    const secret: unknown = systemConfig?.native?.secret;
    if (typeof secret !== 'string' || !/^[0-9a-f]{48}$/.test(secret)) {
        // with an old secret, encrypt() writes the legacy format without prefix: it looks like plain text
        return;
    }
    this.config.password = stored;
    await this.updateConfig({ password: stored });
}
```

Call it at the beginning of `onReady()`.

## Pitfalls

- `updateConfig()` decrypts the stored `native`, merges `newConfig` and encrypts all attributes of `encryptedNative`. A plain-text attribute that is not in `newConfig` goes through decrypt (garbage) and is then stored encrypted as garbage. Pass every plain-text attribute of `encryptedNative` in `newConfig`.
- With a system secret that is not 48 hex digits (very old installations), `encrypt()` falls back to the legacy format without prefix. Then the prefix check cannot tell plain text from encrypted values; leave the value alone.
- Test the migration with a unit test that stores plain text in the instance object and expects the login with that plain text and one `updateConfig()` call. A second test makes sure an encrypted value is not touched.

## Sources

- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/cli/src/lib/setup/setupUpload.ts#L831-L833
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/common-db/src/lib/common/tools.ts#L2684-L2722
- https://github.com/ioBroker/ioBroker.js-controller/blob/6106e08ba766eb92a14b7032380cfc4ccdba0ad6/packages/adapter/src/lib/adapter/adapter.ts#L3123-L3154
- https://github.com/iobroker-community-adapters/ioBroker.starline/blob/v2.0.0/src/main.ts
