* Forked LiviaJanke/FGMEXT to cc87eof/FGMEXT on 25-Apr-25
* purpose to test the processing described in Livia's email of 7-Apr
* copied all cal files to date into the calibration folder on SSD
* copied all 2001 C1 BS files to tmp folder before scp  
`find /cluster/data/raw/2001 -name "C1_??????_B.BS" -exec cp {} . \;`
* added files for 2002
* tar syntax for creating archive  
`tar -czvf C1hk.tar.gz ./hk/C1*`
* check contents
`tar -tvf C1hk.tar.gz`
* extract into the original subfolder  
`tar -xvf C1hk.tar.gz`
