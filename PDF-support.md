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

do adresáře /usr/ghost je třeba umístit ghostscript [zde](https://github-cloud.s3.amazonaws.com/releases/50461376/547768ea-8492-11e6-883a-36b3c05df2c4.tgz?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20161130%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20161130T091818Z&X-Amz-Expires=300&X-Amz-Signature=286e680a9b922027fd5c08c5a1df333465ff5a307e768c185b39a386f8a2fd40&X-Amz-SignedHeaders=host&actor_id=9445927&response-content-disposition=attachment%3B%20filename%3Dghostscript-9.20-linux-x86_64.tgz&response-content-type=application%2Foctet-stream) a přejmenovat jej na gs, případně změnit jeho název k .cfg souboru.






