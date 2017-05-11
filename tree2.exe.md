The Windows tree.exe console program displays directory listings as a tree structure.
Included with the KaosSysIo project is the tree2.exe program.
The tree2.exe program serves 2 purposes:

1. Demonstrate usage of the Kaos.SysIo.DirNode.Vector class iterators.
1. Provide features not present in the Windows version of the program.

The tree2.exe program requires .NET 4 or greater to be installed.

#### Example 1
````
T:\> tree2 /?
````
Output:
````
tree2 [drive:][path] [/F] [/A] [/W] [/SL] [/SN] [/n]

/F   Display the names of the files in each folder. 
/A   Use ASCII instead of extended characters.
/W   Produce output suitable for a static HTML web page.
/SL  Sort lexically.
/SN  Sort naturally.
/n   Indent by n where n is a number.
````
Features unique to tree2.exe are the /S, /W, and /n switches.

#### Example 2

````
T:\>tree2 T:\Unicode /A /F /2
````
Output:
````
T:\Unicode
| Unicode charts.url
|
+-T:\Unicode\Charts
|   U0000 - Controls and Basic Latin.pdf
|   U0080 - C1 Controls.pdf
|   U0100 - Latin Extended - A.pdf
|   U0180 - Latin Extended - B.pdf
|   U2500 - Box Drawing.pdf
|   U2C60 - Latin Extended - C.pdf
|   UFFF0 - Specials.pdf
|
\-T:\Unicode\Data
  | UCD-150209.zip
  | UCD-160620.zip
  |
  \-T:\Unicode\Data\extracts
      UnicodeData-160620.txt
````

#### Example 3
````
T:\>chcp 65001
Active code page: 65001

T:\>tree2 T:\Unicode /F /W > T:\SampleDir.html
````
This will produce the following static web page with collapsible directories:

![web page image](//https://kaosborn.github.io/images/Unicode01.png)