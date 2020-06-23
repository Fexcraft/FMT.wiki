```yaml
Name: TS/IV Rotable Model Objects Exporter
Type: Config/Other
File Extensions: *.json
```

This Exporter allows you to export "Rotable Model Objects" JSON snippets for vehicle configs    
for the "IV" (formely known as "Transport Simulator") Minecraft Mod.

Export info:
- the Exporter expects all [[Marker]]s to be in a group called `tsiv_rmo`
- each marker should be named in a `PartName,variable` pattern (the comma is required!)
- use the marker's `offset` value to define the rotation axis (e.g. x offset 1 = 1 on x axis)
- the exported position values are rotated correctly (status: June 2020) and do not require further edits
