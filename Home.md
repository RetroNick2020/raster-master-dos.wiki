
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




