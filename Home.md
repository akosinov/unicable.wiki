most basic case: u has a STB card on linux system and wants programing Unicable II device, so:

1. download dconv and dsqsend
1. compile dconv using Go (if you don't have Go, use on debian-based linux apt-get install golang)
1. compile dsqsend using gcc
1. make .dsq or .bin file in original app and put it to linux host
1. use `./dconv -i <filename> -it <dsq or bin> -ot dsq -l 6 | ./dsqsend`
<br>if you don't see any error messages then your device programmed.

TESTED ON:<br>
+++Inverto IDLU-UWT110-CUO1O-32P multiswitch. Original Inverto app. I'm 99.99% sure it is ok for IDLU-UST110-CUO1O-32P too.<br>
+++Inverto IDLU-32UL40-UNBOO-OPP LNB. Original Inverto app. I'm 99.99% sure it is ok for IDLU-24UL40-UNMOO-OPP too <br>
