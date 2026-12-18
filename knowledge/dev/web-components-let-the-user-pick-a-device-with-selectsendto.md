---
tags: [web-components, selectsendto, vis-2, devices, jsonconfig]
applies_to: "@iobroker/web-components >= 0.8.0, vis-2 >= 2.20.10, devices >= 4.4.0"
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# Web components: let the user pick a device with selectSendTo, not with objectId

## What

A setting of a web component that names something only the adapter knows (a camera, a device, a location) is better a `selectSendTo` (or `autocompleteSendTo`) than an `objectId`. The object browser of `objectId` lets the user pick any object below `root`, also states or devices of the wrong kind, by their ID. A list the adapter answers shows only what fits, with a readable label. `@iobroker/web-components` supports both types since 0.8.0.

```json
"camera": {
    "type": "selectSendTo",
    "label": { "en": "Camera", "de": "Kamera" },
    "command": "my-adapter:getCameras",
    "data": { "ids": true }
}
```

The host calls `sendTo(instance, command, message)` and takes the answer `[{ value, label }]` as the options, as JSON-Config does. `data` is sent as it is; `jsonData` is a pattern over the values of all settings that gives the message as JSON. So one command can serve a JSON-Config form without a message and the component with `{ ids: true }`.

## Which instance is asked

A component has no instance of its own. Without `instance` in the setting, the host asks `<adapter>.0`, the first instance of the adapter that brings the component (`getSendToRequest` of `@iobroker/web-components`). devices fills `instance` in for JSON-Config (`withSendToInstance`), which would otherwise ask `devices.0`.

If the adapter can have several instances, there are two ways:

- an `instance` setting (`"type": "instance", "adapter": "my-adapter"`) and in the list `"instance": "${data.instance}"` with `"alsoDependsOn": ["instance"]`;
- or `.0` answers for all instances, with values that carry the instance, e.g. the device ID `my-adapter.1.cam`; the adapter reads them with `getForeignObjectsAsync('my-adapter.*', 'device')`.

## Pitfall: a new instance setting and tiles that exist already

`default` of a setting fills only a new tile (`getDefaultSettings`). A tile saved before the `instance` setting existed has no value: `${data.instance}` gives `undefined`, `getSendToRequest` returns null and no request is sent. vis-2 then shows a text field with "Choose the instance first - or type the value" instead of the list. Migrate those tiles, or take the second way above.

## Keep the stored value when replacing objectId

When an `objectId` setting becomes a list, answer with values in the form the old field stored (e.g. the device ID `my-adapter.0.cam`, not only `cam`). Tiles that are set up already then find their value in the list and keep it, and the element needs no second way to read the setting. vis-2 marks a stored value that is not among the options with "Not in the list".

## Back end and fallback

The adapter answers in `onMessage` and needs `common.messagebox: true` (see the entry "selectSendTo and autocompleteSendTo ask the running instance"). By the contract, a host that cannot ask or gets no answer shows a text field, so the value stays editable; vis-2 waits 10 s for the answer. Say in `help` what the list holds and why it can stay empty (the instance does not run or knows nothing yet).

## Hosts

vis-2 renders both types for web components since 2.20.10 (`WebComponentSendToField`), devices since 4.4.0 (through JSON-Config), admin through JSON-Config.

## Sources

- https://github.com/ioBroker/web-components#readme
- https://github.com/ioBroker/web-components/blob/main/src/sendTo.ts
- https://github.com/ioBroker/ioBroker.vis-2/blob/master/packages/iobroker.vis-2/src-vis/src/Vis/WebComponents/WebComponentSendToField.tsx
- https://github.com/ioBroker/ioBroker.devices/blob/master/src-admin/src/WidgetsManager/webComponents.ts
- https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adapterjsonconfig.md
