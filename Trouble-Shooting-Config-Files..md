### Monitor the serial port

When loading config files all errors and warnings are sent to the serial port. They cannot be sent via WiFi or Bluetooth because the error are happening before those networks are setup or connected.

## Indent Issues

```yaml
item: value

group:
  item: value
  group:
    item0: value
    item1: value
```

The hierarchy of the config file represents the hierarchy of the machine. The file items or groups of items. Each group may consist of several items and sub groups. This is designated by indenting. Items indented under a group name belong to that group. If the indenting is wrong, the items will not be applied to the right group. When you see errors or warnings about indenting fix them in the order they appear in the boot messages. If an error occurs near the beginning it can cause a lot of problems later because a large part of the hierarchy can be broken with a single problem.