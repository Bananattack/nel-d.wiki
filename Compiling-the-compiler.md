[[Home]] - [[Compiling the compiler]]

To compile nel, you need to have Digital Mars D2 (`dmd` version 2) installed. D1 will not work, and likely gdc won't either. Once you have `dmd` version 2 installed, you can just run the following command:

    dmd src/nel/*.d src/nel/ast/*.d src/nel/parse/*.d -Isrc -ofnel

To clean up binaries before compiling if you really need to, you can go:

    rm -f nel nel.obj nel.exe nel.map