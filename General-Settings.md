# File Extensions to Sort
If you only want to sort certain file types and ignore other types, you can use this.

# Settings Controlling Updating of Date Taken Metadata
These settings control when the internal metadata of items are updated.

## Update DT Metadata on Sort, If Modified or Has None
If this is enabled, when the current item is sorted, if you changed what its Date Taken should be, then it will run `exiftool` when the file is moved to have it update the internal DT metadata. If you send the item to the Unknown Date Taken folder and this is setting is enabled, any metadata it has is removed using `exiftool`.<br>
If this setting is disabled, the item's internal DT metadata will not be affected.

## Update DT Metadata If Has None, but Has Filename DT