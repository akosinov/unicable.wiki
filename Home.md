most basic case: u has a STB card on linux system and wants programing Unicable II device, so:

1. download dconv and dsqsend
1. compile dconv using Go (if you don't have Go, use on debian-based linux apt-get install golang)
1. compile dsqsend using gcc
1. make .dsq or .bin file in original app and put it to linux host
1. use `./dconv -i <filename> -it <dsq or bin> -ot dsq -l 6 | ./dsqsend`
<br>if you don't see any error messages then your device programmed.