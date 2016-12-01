proarc.cfg : 


    import.pdf_convertor.processor=pdf_cv

    GHOST_HOME=/usr/ghost
    GHOST_EXEC=${GHOST_HOME}/gs
    GHOST_LIBPATH=${GHOST_HOME}

    processor.pdf_cv.exec=${GHOST_EXEC}
    processor.pdf_cv.environment.LD_LIBRARY_PATH=${GHOST_LIBPATH}
    processor.pdf_cv.type=ghostscript
    processor.pdf_cv.arg=-q
    processor.pdf_cv.arg=-dNOPAUSE
    processor.pdf_cv.arg=-r188
    processor.pdf_cv.arg=-sDEVICE\=tiff24nc
    processor.pdf_cv.arg=-sCompression\=lzw

Komprese (poslední řádek konfigurace) je možná pouze v případě že není používán kakadu, nebo je používána verze kakadu podporující komprimované .tiff soubory.

do adresáře /usr/ghost je třeba umístit ghostscript ([link](http://www.ghostscript.com/download/gsdnld.html)) a přejmenovat jej na gs, případně změnit jeho název k .cfg souboru.






