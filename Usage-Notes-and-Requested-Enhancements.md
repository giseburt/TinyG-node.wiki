##Usage Notes
- Enter a ! to feedhold a file. From there you can cancel the job with a ^c^c

##Requested Enhancements
- [ ] Add a function to run a file from the command line without restarting
- [ ] Remove the checksum NaN from the response message. Checksums have been deprecated
- [ ] Function for delay in ms between lines
- [ ] Function for delay in ms between characters


- feel free to npm down the latest and try it
  - just pushed and published
  - simple usage:
  - g FILENAME -g LOGFILE
  - typing ! or ~ is immediate
  - CTRL-C sends ! if not in feedhold, and exits if in feedhold
  - CTRL-D is passed to the board and otherwise not handled specially
  - install command again:
  - sudo npm install -g tinyg --build-from-source
  - from anywhere
