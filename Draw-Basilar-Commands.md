Some basic draw commands that can be used to test an installation and 3party libs

    pload ALL
    vinit
    # create a simple shape or restore some from disk, e.g.
    box b 10 20 30 # creates a box
    restore myfile.brep b # loads a BRep file and names a variable b
    vdisplay b
    vsetdispmode b 1 # sets shading
    vfit # fits
    
    now to test:
    vcolorscale # this will draw a color scale which internally uses fonts
    so it will touch ftgl and hence FreeType
    
    vexport myfile.pdf #or other extensions, e.g. ps, svg,... - this will
    test gl2ps
    
    vdump myfile.png # or other extensions, e.g. bmp, jpg, ... - this will
    test FreeImage
    
    vrecord <parameters> # see ViewerTest_Avicommands.cxx for details on
    usage - this will test avi output

for any command you can type:
    help <command> (e.g. help vexport)
and sometimes the command without parameters to get more usage
details.