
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


