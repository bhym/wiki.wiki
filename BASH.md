* write ${#var} to find the length of $var
* write ${FFN:n:m} to get the n to end substring. If m is specified, get from n to lenght m. You can use negative for counting from the end

* TSTR=my.first.file.txt

* echo ${TSTR%.*}  # prints my.first.file
* echo ${TSTR%%.*} # prints my
* echo ${TSTR#*fi} # prints rst.file.txt
* echo $TSTR##*fi} # prints le.txt

* NAME="joe Hackaday"

* echo ${NAME^} # prints Joe Hackaday (first match of any character)
* echo ${NAME^^} # prints JOE HACKADAY (all of any character)
* echo ${NAME^^[a]} # prints joe HAckAdAy (all a characters)
* echo ${NAME,,] # prints joe hackaday (all characters)
* echo ${NAME,] # prints joe Hackaday (first character matched and didn't convert)
* NAME="Joe Hackaday"
* echo ${NAME,,[A-H]} # prints Joe hackaday (apply pattern to all characters and convert A-H to lowercase)

* echo ${OTERM:=vt100}  # now OTERM is vt100 if it was empty before
