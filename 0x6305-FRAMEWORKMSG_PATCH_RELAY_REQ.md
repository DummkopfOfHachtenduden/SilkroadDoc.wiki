```cs
// Massive
2   ushort  fileCount
foreach(file)
{
    4   uint    file.ID
    4   uint    file.Version
    1   byte    file.DivisionID
    1   byte    file.ContentID
    1   byte    file.ModuleID
    256 string  file.FileName
    256 string  file.FilePath
    4   uint    file.FileSize
    1   byte    file.FileType
    4   uint    file.FileTypeVersion
    1   byte    file.ToBePacked
    2   ushort  file.timeModified.Year
    2   ushort  file.timeModified.Month
    2   ushort  file.timeModified.Day
    2   ushort  file.timeModified.Hour
    2   ushort  file.timeModified.Minute
    2   ushort  file.timeModified.Second
    4   uint    file.timeModified.Microsecond
    1   byte    file.Valid
}
```