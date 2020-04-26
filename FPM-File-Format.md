# FPM File

Rather peculiar file format. Seems to comprise of a nested group format as follows:
Root -> Directory(s) -> Subdirectory(s) -> File(s)

File data is consists of:
 - Header,
 - List of Vertex structs containing vertex coordinates, normal vector and UV coordinates
 - List of Face Data in Triangle strip format

All values are in Little Endian format.

## File Layout

| Address | Field  | Size | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x0 | Magic String | 4 byte | "FPM1" |
| 0x4 | File Size | 4 byte | Length of this file |
| 0x8 | 0x20 | 4 byte | Literal 0x20 |
| 0xc | Unknown | 4 byte | Possibly the position of center object? Points to one of the files |
| 0x10 | Padding | 0x50 bytes | Most likely garbage data | 
| 0x60 | Unknown | 0x20 bytes | Appears to be two set of coordinates |
| 0x80 | Number of Directories | 4 byte | Number of Directories | 
| 0x84 | First Directory Address | 4 byte | Position of first file header |
| 0x88 | Number of Texture Files | 4 byte | Number of Unique Texture Files used by this model |
| 0x8c | 0x90 | 4 byte | Literal 0x90 |
| 0x90 | Texture Data Struct | sizeof(Texture Struct) x *(0x88) | 
| ? | Texture File Names | ? | List of NULL terminated File names. Doesn't include the extension (.fsh) |
| ? | Directory List | See below | List of directories |
| ? | Sub-Directory List | See below | List of subdirectories |
| ? | File List | See below | List of files |
| ? | Payload | ? | Actual mesh data |

## File Structures 

### Texture Struct:
| Field  | Size | Description |
| ------------- | ------------- | ------------- |
| Name Offset  | 4 bytes  | Absolute position of filename string |
| Unknown | 4 bytes | ? |
| Unknown  | 4 bytes   | ? |

### Directory Header
| Field  | Size | Description |
| ------------- | ------------- | ------------- |
| Unknown  | 32 bytes  | Garbage Data? |
| Num Subdirs | 4 bytes | Number of subdirectories in this directory |
| First Subdir Addr |  4 bytes | Absolute position of first subdirectory. Subdirectory headers are laid out sequentially |
| NULL  | 8 bytes   | Literal 0x0 |

### Sub-Directory Header
| Field  | Size | Description |
| ------------- | ------------- | ------------- |
| Unknown  | 32 bytes  | Garbage Data? |
| Num Files | 4 bytes | Number of files in this subdirectory |
| NULL  | 4 bytes   | Literal 0x0 |
| First File Addr |  4 bytes | Absolute position of first file header. File headers are laid out sequentially |
| NULL  | 4 bytes   | Literal 0x0 |

### File Entry Header
| Field  | Size | Description |
| ------------- | ------------- | ------------- |
| Unknown  | 32 bytes  | Garbage Data? |
| File Address | 4 bytes | Number of files in this subdirectory |
| NULL  | 4 bytes   | Literal 0x0 |
| Unknown | 4 bytes   | ? |
| Texture Index | 2 byte | 0-based index of the texture (From Texture Struct List) |
| 0x3f80 | 2 byte | Literal 0x3f80 |

## Payload Layout

| Field  | Size | Description |
| ------------- | ------------- | ------------- |
| Header | 48 bytes  | Header containing file information (see below) |
| Vertex Data List | (Vertex Struct Len) x (Vertex Struct Count) | Struct for each vertex and its associated Normal vector and UV map coordinates |
| Face Data | (2 byte) * (Face Struct Count) | Each entry is a Triangle Strip | 

### File Header Struct
| Field  | Size | Description |
| ------------- | ------------- | ------------- |
| 0x32 | 4 bytes | Literal 0x32 |
| Face Data Offset  | 4 bytes | Start Offset of Triangle Strip List |
| 0x121 | 2 bytes   | Literal 0x121 |
| Face Struct Count | 2 byte | Number of Entries representing Tstrips (2-byte each)
| Vertex Struct Len | 1 byte | Length of each vertex struct entry. 0x24 in most files, with the exception of Bludgeon file where it's 0x20 |
| 0x5 | 1 byte | Literal 0x5 |
| Vertex Struct Count | 2 byte | Number of Vertex structs in the file (each one is 'Vertex Struct Len' long |
| Unknown | 2 byte | ? |
| NULL | 4 byte | Literal 0x0 |
| Filler | 16 bytes | 0x1 followed by 0x0s |

### Vertex Data Struct
| Field  | Size | Description |
| ------------- | ------------- | ------------- |
| X, Y, Z | 3x 4 byte float | X,Y,Z positions of the vertex |
| Normal |  3x 4 byte float | Normal vector values |
| U, V | 2 x 4 byte  float | U,V mappings to texture file |
| Unknown | 4 byte | Not present if Vertex Struct Len == 0x20 |

