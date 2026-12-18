---
tags: [web-components, selectsendto, vis-2, devices, jsonconfig]
applies_to: "@iobroker/web-components >= 0.8.0, vis-2 >= 2.20.10, devices >= 4.4.0"
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# Web components: let the user pick a device with selectSendTo, not with objectId

## What

A setting of a web component that names something only the adapter knows (a camera, a device, a location) is better a `selectSendTo` (or `autocompleteSendTo`) than an `objectId`. `objectId` can be narrowed only with `types` and `root`, so it cannot tell a camera from another device below the same `root`, and the user picks by ID. A list the adapter answers shows only what fits, with a readable label. `@iobroker/web-components` supports both types since 0.8.0.

```json
"camera": {
    "type": "selectSendTo",
    "label": { "en": "Camera", "de": "Kamera" },
    "command": "getCameras",
    "data": { "ids": true }
}
```

`command` is the plain command name. The instance that is asked is not part of it; it comes from `instance` (see below). The host calls `sendTo(instance, command, message)` and takes the answer `[{ value, label }]` as the options, as JSON-Config does. `data` is sent as it is; `jsonData` is a pattern over the values of all settings that gives the message as JSON. If the adapter already answers the same command for its own JSON-Config, it can tell the component apart by a field in the message (here `ids`); that is a convention of the adapter, not of the contract.

## Which instance is asked

A component has no instance of its own. Without `instance` in the setting, the host asks `<adapter>.0`, the first instance of the adapter that brings the component (`getSendToRequest` of `@iobroker/web-components`). devices fills `instance` in for JSON-Config (`withSendToInstance`), which would otherwise ask `devices.0`.

If the adapter can have several instances, there are two ways:

- an `instance` setting (`"type": "instance", "adapter": "my-adapter"`) and in the list `"instance": "${data.instance}"`. The host asks again when the instance changes, so `alsoDependsOn` is only needed for other settings;
- or `.0` answers for all instances, with values that carry the instance, e.g. the device ID `my-adapter.1.cam`.

## Pitfall in vis-2: a new instance setting and widgets that exist already

vis-2 writes the `default` of a setting only into a widget it creates. A widget saved before the `instance` setting existed has no value: `${data.instance}` gives `undefined`, `getSendToRequest` returns null and no request is sent. The field is a text field with "Choose the instance first - or type the value". If the setting has a `default`, the instance field may even show it: vis-2 displays the default when there is no value (`null` or `undefined`), without storing it. Migrate those widgets, or take the second way above.

devices is not affected when the setting has a `default`: it fills every value a tile lacks with the default of the manifest (`getElementSettings`).

## Keep the stored value when replacing objectId

When an `objectId` setting becomes a list, answer with values in the form the old field stored (e.g. the device ID `my-adapter.0.cam`, not only `cam`). Tiles that are set up already then find their value in the list and keep it, and the element needs no second way to read the setting. vis-2 marks a stored value that is not among the options with "Not in the list".

## Back end and fallback

The adapter answers in `onMessage` and needs `common.messagebox: true`; see the entry "selectSendTo and autocompleteSendTo ask the running instance". A host that cannot ask or gets no answer shows a text field, so the value stays editable. vis-2 waits 10 s for the answer.

## Hosts

vis-2 renders both types for web components since 2.20.10 (`WebComponentSendToField`), devices since 4.4.0 (through JSON-Config), admin through JSON-Config.

## Sources

- https://github.com/ioBroker/web-components/blob/2cd660c46613e4c5207f16c6b0c0bc47a310e8b6/README.md#L97-L143
- https://github.com/ioBroker/web-components/blob/2cd660c46613e4c5207f16c6b0c0bc47a310e8b6/src/sendTo.ts#L67-L96
- https://github.com/ioBroker/ioBroker.vis-2/blob/f3a52308b707bf1bfa911e99cadb7f933522a191/packages/iobroker.vis-2/src-vis/src/Vis/WebComponents/webComponentSendTo.ts#L15-L19
- https://github.com/ioBroker/ioBroker.vis-2/blob/f3a52308b707bf1bfa911e99cadb7f933522a191/packages/iobroker.vis-2/src-vis/src/Vis/WebComponents/WebComponentSendToField.tsx#L100-L151
- https://github.com/ioBroker/ioBroker.vis-2/blob/f3a52308b707bf1bfa911e99cadb7f933522a191/packages/iobroker.vis-2/src-vis/src/i18n/en.json#L1119-L1124
- https://github.com/ioBroker/ioBroker.vis-2/blob/f3a52308b707bf1bfa911e99cadb7f933522a191/packages/iobroker.vis-2/src-vis/src/Editor.tsx#L1044-L1050
- https://github.com/ioBroker/ioBroker.vis-2/blob/f3a52308b707bf1bfa911e99cadb7f933522a191/packages/iobroker.vis-2/src-vis/src/Attributes/Widget/WidgetField.tsx#L605-L611
- https://github.com/ioBroker/ioBroker.vis-2/blob/e1bf7a369a0119a0bbd4bb103e92d8bdf474ed12/README.md#L397
- https://github.com/ioBroker/ioBroker.devices/blob/ecb1583e5d0af1fd5360f39597513baf1323c3ef/src-admin/src/WidgetsManager/webComponents.ts#L107-L206
- https://github.com/ioBroker/ioBroker.devices/blob/3538c132921ef5cfc6249eeadd0c9c3c912f9b68/README.md#L140
