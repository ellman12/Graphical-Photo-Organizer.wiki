# File Extensions to Sort
If you only want to sort certain file types and ignore other types, you can use this.

# Settings Controlling Updating of Date Taken Metadata
These settings control when the internal metadata of items are updated. It is recommended to leave both of these settings on.

## Update DT Metadata on Sort, If Modified or Has None
If this is enabled, when the current item is sorted, if you changed what its Date Taken should be, then it will run `exiftool` when the file is moved to have it update the internal DT metadata. If you send the item to the Unknown Date Taken folder and this is setting is enabled, any metadata it has is removed using `exiftool`.<br>
If this setting is disabled, the item's internal DT metadata will not be affected.

## Update DT Metadata If Has None, but Has Filename DT
If this is enabled, if the current item _does not_ currently have internal DT metadata but it _does_ have a filename Date Taken, when the item is sorted, its internal DT metadata will be updated with the DT from the filename. If this is off or if the item already had metadata DT (_not_ from the filename), this setting has no effect.