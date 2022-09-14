### NOTE: Alternate data streams exist only on a NTFS drive.
# What are alternate data streams?
Alternate data streams are basically nested files. Their path is `Drive:\path\to\file:altdatastream`.
Alternate data streams can not be viewed by Windows Explorer (even when you show hidden & system files).
# How can I use alternate data streams?
Alternate data streams can be used to hide games from your brother, create an illusion that four lines of batch script is enough to create a full on game (C# knowledge required), or to hide secret government information (saying you are part of the FBI, CIA, exc.).
To access an alternate data stream, run one of the following commands.
* `notepad Drive:\path\to\file:altdatastream` to open a file in notepad
* `expand Drive:\path\to\file:altdatastream Drive:\path\to\save\altdatastream` to copy a file from an alternate data stream to a path that isn't in the format `Drive:\path\to\file:altdatastream`
* `type Drive:\path\to\file Drive:\path\to\file:altdatastream` to copy a file into the format `Drive:\path\to\file:altdatastream`