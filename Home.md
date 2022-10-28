                       Raster Master 
INTRODUCTION

  Raster Master is a powerful graphic editor that allows
programmers and developers to create and manipulate small images.
Raster Master can edit images from 1X1 pixel up to 100X100
pixels. Images can be saved in standard PCX format or as source
code making it easy to add to your programs.  Raster Master was
designed to work in conjunction with other toolkits and graphic
libraries such as Fastgraph and TEGL Windows Toolkit as well as
the standard graphic libraries for Turbo C, QuickC, Turbo Pascal,
and QuickBasic.  Additional BMP and ICO formats are supported for
Windows 3.


REQUIREMENTS

  VGA Card, SVGA optional for the 256 color mode
  Mouse
  DOS 3.0 or higher



USING THE EDITOR

OPEN/SAVE:  Click in the FILENAME area and type in the name.

Any FILE in the FILE LISTING can be selected by simply pointing
to it.

DIRECTORIES can be accessed in one of two ways.  Either by
changing the contents of the DIRECTORY area or pointing to the
actual directory in the listing.

CHANGING THE OPEN FORMAT: Press the RIGHT mouse button over the
OPEN gadget. 

CHANGING THE SAVE FORMAT: Press the RIGHT mouse button over the
SAVE gadget.

Use the up and down gadgets to select the new format.



 CLR       Clears the screen.

 UNDO      Deletes last step taken.

 GRID      Toggles the grid ON/OFF.

 SIZE      Allows you to select the size of the zoom area.
           25x25, 50x50, 100x100 pixels are supported.  The
           scrollers can be used to move to different areas
           of the image when in the 25x25 or 50x50 zoom mode.

 VIEW      Previews  drawing in one of the listed resolutions.

 MODE      Toggles between 16 and 256 color mode.
           Note: ONLY registered users will be given the
           opportunity to save their images in the 256
           color mode.

 EXIT      Exits Raster Master.

 CLIP      Switches to clip mode allowing you perform the        
           following functions.

           OPEN/SAVE: Works the same way as the OPEN/SAVE
                      described above.  When OPENing/Saving,
                      only the clipped area will be affected.

           HFLIP/VFLIP: Horizontally/vertically flips the
                        clipped image.

           LEFT/RIGHT/UP/DOWN:  Scrolls the clipped image in
                                the appropriate direction.

           EXIT:  Returns to the main menu.


DRAWING TOOLS

      FREEHAND DRAWING  Move the pointer inside the zoom area and
                        click to plot a pixel.

      SPRAY PAINT  Randomly plot pixels until release of mouse   
                   button.

      FLOOD PAINT  Fills an enclosed area with the current
                   color. 

      ALL remaining tools work by selecting the starting point,
      dragging the mouse, then releasing the mouse button.


SELECTING COLORS

Simply select  the color of your choice.  In the 256 color mode
you can scroll through the remaining colors by pressing on the up
or down gadgets.


PALETTE EDITING

Press the PAL gadget, select a color, use the RGB scrollers and
gadgets to modify the color.


ADDING GRAPHICS TO YOUR PROGRAMS

  One of the great features of Raster Master is its ability
  create images compatible with the standard graphic libraries
  included with Turbo C, QuickC, Turbo Pascal, and QuickBASIC.
  Raster Master also supports additional libraries like Fastgraph
  and TEGL Windows Toolkit.  Source code can be generated for    
  images, palettes, and mouse pointers.


1.  RM RAW               - Raster Master's RAW format.

2.  Palette              - Binary format containing RBG values.
3.  Palette (C)          - Source code in C for the palette.
4.  Palette (PAS)        - Source code in Pascal for the palette.
5.  Palette (BAS)        - Source code in BASIC for the palette.

6.  TP/TC (Binary)       - Turbo C/Pascal binary image format to
                           be displayed with the putimage        
                           function.
                     
                           see Demo1.c for Turbo C
                           see Demo1.pas for Turbo Pascal
                           For 256 color images you must use the
                           supplied SVGA256.bgi driver.


7.  TP Constants         - Turbo Pascal source code for format 6
                           see Demo2.pas

8.  TC Constants         - Turbo C source code for format 6
                           see Demo2.c

9.  QC/QB (Binary)       - QuickC/BASIC binary image format to be
                           displayed with _putimage (QC) or PUT  
                           (QB).
                           See Demo3.c for QuickC
                           See Demo1.bas for QuickBASIC


10. QC Constants         - QuickC source code for format 9
                           see Demo4.c

11. BASIC DATA           - QuickBASIC source code for format 9
                           see Demo2.bas

12. TEGL DEF             - TEGL Windows Toolkit text based HEX   
                           format
                           Refer to manual and TEGL code for DEF.



13. PPR  Fastgraph       - Fastgraph Packed Pixel Run format. 16
                           colors or less.

14. SPR  Fastgraph       - Fastgraph Single Pixel Run format. max
                           256 colors.

15. FG PPR (C)           - C code for format 13
16. FG SPR (C)           - C code for format 14
17. FG PPR (PAS)         - Pascal code for format 13
18. FG SPR (PAS)         - Pascal code for format 14
19. FG PPR (BAS)         - Basic code for format 13
20. FG SPR (BAS)         - Basic code for format 14


                          Refer to the Fastgraph user and        
                          reference manuals.                     
                          Use the included program xinfo.exe to  
                          obtain the run count and width from    
                          Raster Master created  SPR and PPR    
                          files.




21. Mouse (C)            - C code for mouse image.
22. Mouse (PAS)          - Pascal code for mouse image.
23. Mouse (BAS)          - Basic code for mouse image



                          When saving in this format only the    
                          first 16X16 pixels from the left top   
                          corner will be saved. If the image is  
                          clipped only the first 16X16
                          pixels starting from the top left      
                          corner of the clipped image will be    
                          saved.


                          The colors black, white, and dark blue
                          are used to build the mouse image. Dark
                          blue will be considered transparent.   
                          Any other color is used to indicate that
                          the screen pixel under the mouse image 
                          will be inverted. 







THE 'RAW' FORMAT

  Raster Master supports its own format for saving and retrieving
files.  The format is broken up into three main parts. The
Header, Palette, and Image portions.

                       ---  HEADER  ---
Bytes
-----
1 , 2 - Width of Image
3 , 4 - Height of Image
5 , 6 - Number of Colors - if 0 image does not contain a palette

                      ---  PALETTE  ---

7 , 8 , 9  - Red, Green, Blue values of the first color.
             The values will range from 0 to 63. Each additional
             three bytes indicate the values of the next color.  
             For an image that contains 16 colors the PALETTE    
             size will be 48 bytes (3*16).  

                        ---  IMAGE ---

What ever follows after the palette is the actual image. The
first byte following the palette will be the first pixel starting
from the left top corner. The remaining pixels follow row by row.
Each pixel takes exactly one byte no matter how many colors there
are in the image.


THE API

  Raster Master also supports additional formats with its tiny
API system.  Raster Master does this by allowing the programmer
to write a conversion program that will be executed automatically
when the format is selected. When selecting the change format
option (RIGHT mouse over OPEN or SAVE) Raster Master will look
for a file called RM.FIL. This is a standard TEXT file that will
contain the parameters of your conversion program. Lets say you
want to write a conversion program that will save your image as a
GIF file. The first line of RM.FIL should be:

RAW2GIF.EXE GIF 1 W CIS GIF FORMAT
   |         |  | | |_________________  Format Description 
   |         |  | |
   |         |  | |___________________  Read/Write
   |         |  |  
   |         |  |_____________________  Format Number            
   |         |
   |         |________________________  Format Extension
   |
   |__________________________________  Filename                 
                          
                                       
FILENAME of conversion program must 12 characters or less.
FORMAT EXTENSION must be 3 characters or less
FORMAT NUMBER must be 3 character or less
FORMAT TYPE must 1 character. Either 'W' OR 'R'. The W indicates
            that the listed format will only appear in the 'Save
            format menu.'  The R indicates that it will appear in
            the 'open format menu.'
FORMAT DESCRIPTION must be 20 characters or less

The FORMAT EXTENSION is required by the file requester to list
the appropriate files.

The FORMAT number is what will be passed to your conversion
program in the command line parameters.  One conversion program
can have more than one input and/or output format(s).

The conversion program will be executed by Raster Master in the
following manner when a file is being saved:

RAW2GIF.EXE <FILENAME> <FORMAT NUMBER>

Once your conversion takes over there will be a file called
RM$$.RAW in the current directory that it must convert to the
specified format and name. The RM$$.RAW file is saved just like
the previously described RAW format. The RM$$.RAW file will be
deleted by Raster Master automatically after your conversion
program is through with it.

If your going to write a conversion program that reads an image
into Raster Master you must create the RM$$.RAW file from your
original format. Raster Master passes the following parameters
when executing a conversion program for reading an image.

GIF2RAW <FILENAME> <FORMAT NUMBER> <X> <Y> <X2> <Y2> <PAL>

The additional information indicates the co-ordinates that the
image will be displayed in. If the <PAL> value is 1 it means that
you may include a palette in the RM$$.RAW file. If 0 it means
that a palette is not required and will not be used.

Your conversion program should not display any kind of messages.




      ///////////                               //////////
     ///      ///                       //     ///     ///                   //
    ///////////    ///////  ///////  ///////  //////////   //////  ////// //////
   ///    ///     //   //  //         //     ///          //  //  //       //
  ///     ///    //   //  //////     //     ///          //  //  //       //
 ///     ///    //   //      //     //     ///          //  //  //       //
///     ////   ////////  /////     //     ///          //////  //       //



INTRODUCTION                                                               

  The RastPort is an image conversion program for programmers.  It allows
  you to convert PCX files to a format useable by your compiler or graphics
  library. The converted format (XGF) can be displayed with your compilers
  PutImage function.

  With the RastPort you can create XGF files from 2 to 256 colors that an
  be displayed in Turbo C, QuickC, Turbo Pascal, and QuickBASIC.  PCX files
  can also be converted to SPR/PPR format used by the Fastgraph Library.  The
  RastPort can also combine and convert individual files to build a resource
  file.


REQUIREMENTS                                                               
   Dos 3.1 or higher

FREEWARE                                                                   

     This program is FREE, use it for what ever purpose you wish.
 
 
USING RASTPORT                                                             

    RASTPORT infile outfile format     - To convert a single file
    RASTPORT @filelist                 - To convert all the files in filelist
    RASTPORT @reslist outfile res      - To convert and create a resource file


CONVERTING ONE FILE AT A TIME                                              

  The <infile> must be a standard PCX file containing 2-256 colors.
  The <outfile> will be either XGF,RAW,SPR, or PPR depending on the
  selected format.

  The format must be TCx,TPx,QBx,PBx,QCx,SPR, or PPR.  The x must be
  substituted for the amount of colors, values can be 2,4,16, and 256.

  TC16 would create an XGF file that can be displayed in the 16 color
  modes using Turbo C. Use the supplied source code to display 16 and
  256 color XGF files.

  SPR/PPR are standard pixel run formats used by the Fastgraph library, use
  the xinfo.exe utility to determine the width and run count.

CONVERTING FILES USING A LIST                                              

  Create a standard text file containing the input file, output file, and
  format.  To convert the files in the listfile type RASTPORT @LISTFILE

  Sample LISTFILE

      FILE1.PCX FILE1.XGF TC16
      FILE2.PCX FILE2.XGF TC256

CREATING RESOURCE FILES                                                    

  Create a standard text file containing the input file, resource id, and
  format. The input file must be a PCX file in order to be converted to
  another format.  The resource id is a 12 letter/number identifying that
  file.  The format can be any of the formats listed above.  If you do not
  wish to convert the input file to any format simply include the word
  ADD where the format should be.

  To create the resource file type RASTPORT @RESLIST OUTFILE RES
  The OUTFILE will be the resource file containing all the files in your
  RESLIST.

  Sample RESLIST

      FILE1.PCX CAR TC16
      FILE2.PCX BIRD TC256
      FILE3.DAT DATA ADD





       //////////     ////    /////////  //////////   ////////  //////////
      ///      //   //  //   //             //       //        ///      //
     //////////   ////////  /////////      //       //////    //////////
    ///    //    //    //         //      //       //        ///    //
   ///     ///  //    //   ////////      //       ////////  ///     ///


               /////////////    //       //       //////////
              ///         /    //       //       //       //
             ///              //       //       //////////
            ///              //       //       //
           ///         /    //       //       //
          /////////////    ///////  //       //




INTRODUCTION                                                               

 Raster Clip is a screen clipping utility for programmers.  PCX/BMP files
 can be loaded clipped and saved in XGF format which can easily be loaded into
 your programs using the supplied code.  Additional save formats (SPR/PPR) are
 also included for Fastgraph users.

REQUIREMENTS                                                               

   Dos 3.1 or higher
   EGA, VGA, or SVGA display card
   Mouse

FREEWARE                                                                   

     This program is FREE, use it for what ever purpose you wish.

USING THE RASTER CLIP                                                      

 From the main menu you can open, save, clip, change screen modes, or
 change the save/open format.  The default save/open format is PCX, you can
 change that by selecting save with the <RIGHT> mouse button.  Other formats
 include BMP, RAW, and PAL. Raster Clip also contains save only formats for
 SPR/PPR (Fastgraph) and XGF. Use the supplied source code to display XGF files.

 The clip option allows you to specify a portion of the screen that you can
 use to import another files or save part of the screen.  The copy option can
 also be used to duplicate the clipped area to different parts of the screen.
 Select main to return to the main menu.


 The mode option allows you to switch to different screen modes.  Use the
 exit option to exit the program.

 Raster Clip also allows you to execute script files.  From the command line
 type RCLIP @FILE.  The @File must contain valid script commands that can be
 executed to achieve most of functions available by Raster Clip.


* SCRIPT COMMANDS                                                            

*    '                                          Comment
*    SCREEN screen_mode                         Set Screen Mode
*    OPEN_PCX filename x y x2 y2                Read PCX file
*    SAVE_PCX filename x y x2 y2                Write PCX file
*    OPEN_BMP filename x y x2 y2                Read BMP file
*    SAVE_BMP filename x y x2 y2                Write BMP file
*    SAVE_PAL filename                          Write Palette file
*    OPEN_PAL filename                          Read Palette file
*    SAVE_XGF format filename x y x2 y2         Write XGF file
*             format = TP or TC or QB or QC

*    SAVE_SPR filename x y x2 y2                Write SPR file
*    SAVE_PPR filename x y x2 y2                Write PPR file
*    RUN filename                               execute an external program

  screen mode can be 320x200x16, 640x200x16, 640x350x16, 640x480x16,
                     800x600x16, 1024x768x16, 320x200x256, 640x400x256,
                     640x480x256, 800x600x256, 1024x768x256.




THE 'RAW' FORMAT

The format is broken up into three main parts. The header, palette, and image
portions.

                       ---  HEADER  ---
Bytes
-----
1 , 2 - Width of Image
3 , 4 - Height of Image
5 , 6 - Number of Colors - if 0 image does not contain a palette

                      ---  PALETTE  ---

7 , 8 , 9  - Red, Green, Blue values of the first color. The values will range
             from 0 to 63. Each additional three bytes indicate the values of
             the next color. For an image that contains 16 colors the PALETTE
             size will be 48 bytes (3*16).  

                        ---  IMAGE ---

What ever follows after the palette is the actual image. The first byte
following the palette will be the first pixel starting from the left top corner.
The remaining pixels follow row by row. Each pixel takes exactly one byte no
matter how many colors there are in the image.



THE 'RES' FORMAT


Bytes
-----
1,2,3 - Identification field. Should spell RES in ascii
4,5   - Number of resource items in the file

The next 22 bytes contain the TYPE, ID, OFFSET, and SIZE of first resource
item. If there is a second item the format continues with the next 22 bytes
and so on.

6,7   - TYPE
8-19  - ID
20-23 - OFFSET
24-27 - SIZE

The TYPE field indicates what kind of format it was converted to with the
RastPort. The ID is a 12 letter/number put in the by the user to describe
the resource item. The OFFSET indicates where in the resource file the item
is located. The last field describes the size of the resource item.


