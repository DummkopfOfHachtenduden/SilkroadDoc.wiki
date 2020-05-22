There are numerus file formats designed by Joymax to fulfill specific jobs in their self-written engine.
You can see how (most of them) relate to each other on the image below.

## Format relations
[![Thumbnail](http://i.imgur.com/TXtW62ql.png)](http://i.imgur.com/TXtW62q.png "Click to see fullscreen version")

## Current formats
The following table contains all formats and their specific version currently used.

File extension               | Header                           | Structure    | Status 
---------------------------- | -------------------------------- | -----------  | ---------- 
Pack File (*.pk2)            | JoyMax File Manager!|[[JMXPACK]] | **Complete** | **100%**
Nav Mesh File (*.nvm)        | [[JMXVNVM 1000]]|[[JMXVNVM-1000]]    | Incomplete   | 95%
Dungeon File (*.dof)         | [[JMXVDOF 0101]]|[[JMXVDOF-0101]]    | **Complete**   | _Debug_
Resource (*.bsr)             | [[JMXVRES 0109]]|[[JMXVRES-0109]]    | Incomplete   | 90%
Compound  (*.cpd)            | [[JMXVCPD 0101]]|[[JMXVCPD-0101]]    | **Complete** | _Debug_
Mesh (*.bms)                 | [[JMXVBMS 0110]]|[[JMXVBMS-0110]]    | **Complete** | _Debug_
Material (*.bmt)             | [[JMXVBMT 0102]]|[[JMXVBMT-0102]]    | **Complete** | _Debug_
Texture (*.ddj)              | [[JMXVDDJ 1000]]|[[JMXVDDJ-1000]]    | **Complete** | **100%**
MapObject (*.o2)             | [[JMXVMAPO1001]]|[[JMXVMAPO1001]]    | **Complete** | _Debug_
MapMesh (*.m)                | [[JMXVMAPM1000]]|[[JMXVMAPM1000]]    | **Complete** | _Debug_
MapTexture (*.t)             | [[JMXVMAPT1001]]|[[JMXVMAPT1001]]    | **Complete** | _Debug_
MapProject (*.mfo)     | [[JMXVMFO 1000]]|[[JMXVMFO-1000]]    | **Complete** | **100%**
MapEnvironment (*.ifo)      | [[JMXVENVI1003]]|[[JMXVENVI1003]]    | **Complete** | _Debug_
MapObjectIndex (*.ifo)      | [[JMXVOBJI1000]]|[[JMXVOBJI1000#objectifo]]    | **Complete** | **100%**
MapObjectStrings (*.ifo)     | [[JMXVOBJI1000]]|[[JMXVOBJI1000#objectstringifo]]    | **Complete** | **100%**
MapObjectExtensions (*.ifo) | [[JMXVOBJI1000]]|[[JMXVOBJI1000#objextifo]]    | **Complete** | **100%**
Map2DTileIndex (*.ifo)       | [[JMXV2DTI1001]]|[[JMXV2DTI1001]]    | **Complete** | **100%**
Skeleton (*.bsk)             | [[JMXVBSK 0101]]|[[JMXVBSK-0101]]    | **Complete** | _Debug_
Animation (*.ban)            | [[JMXVBAN 0102]]|[[JMXVBAN-0102]]    | **Complete** | _Debug_
Particle (*.efp)             | [[JMXVEFF 0011]]|[[JMXVEFF-0011]]    | Incomplete   | 5%
AI_NAVIGATION (*.dat)   | AINavData | [[AINavData]]          | Incomplete   | 50%
NewInterface (*.2dt)         | CNIF |[[NewInterface]]            | **Complete** | _Debug_
SilkroadVersion (SV.T)      | SV.T |[[SVT]]                     | **Complete** | **100%**
gmwpfort (*.dat) | [[gmwpfort]] | **Complete** | **99%**
DIVISIONINFO (*.txt) | [[DivisionInfo]] | **Complete** | **100%**
GATEPORT (*.txt) | [[Gateport]] | **Complete** | **100%**
SilkCfg (*.dat) | [[SilkCfg]] | **Complete** | _Debug_
SRChattingBlockingList (*.dat) | [[SRChattingBlockingList]] | **Complete** | **100%**
SROptionSet (*.dat) | [[SROptionSet]] | **Complete** | _Debug_
SRExtQSOption (*.txt) | [[SRExtQSOption]] | **Complete** | _Debug_
wndpos (*.dat) | [[wndpos]] | **Complete** | _Debug_

## Current formats(C#)
The following table contains all formats c# and their specific version currently used.

File extension               | CS File                           | Status 
---------------------------- | -------------------------------- | ---------- 
Resource (*.bsr)             | [JMXVRES 0109 C#](https://github.com/DummkopfOfHachtenduden/SilkroadDoc/wiki/JMXVRES-0109---C%23)    | 90%

## Obsolete formats
The following table contains file formats I found being obsolete. The open beta client might still use some of these formats.

File extension               | Header                           | Structure    | Status 
---------------------------- | -------------------------------- | -----------  | ---------- 
~~Resource (*.bsr)~~         | [[JMXVRES 0107]]|[[JMXVRES-0107]]    | ~~Obsolete~~| ~~Obsolete~~
~~Resource (*.bsr)~~         | [[JMXVRES 0108]]|[[JMXVRES-0108]]    | ~~Obsolete~~| ~~Obsolete~~
~~Mesh (*.bms)~~             | [[JMXVBMS 0109]]|[[JMXVBMS-0109]]    | ~~Obsolete~~ | ~~Obsolete~~
~~MapObject (*.o)~~          | [[JMXVMAPO1000]]|[[JMXVMAPO1000]]    | ~~Obsolete~~| ~~Obsolete~~
~~Map Info Files (*.ifo)~~   | [[JMXVCAMR1002]]|[[JMXVCAMR1002]]    | ~~Obsolete~~| ~~Obsolete~~
~~Animation (*.ban)~~        | [[BAN]]|[[BAN]]                      | ~~Obsolete~~| ~~Obsolete~~
~~Animation (*.ban)~~        | [[JMXVBAN 0101]]|[[JMXVBAN-0101]]    | ~~Obsolete~~ | ~~Obsolete~~
~~Particle (*.efp)~~        | [[JMXVEFF 0010]]|[[JMXVEFF 0010]]    | ~~Obsolete~~ | ~~Obsolete~~