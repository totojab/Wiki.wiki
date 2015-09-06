Bash
=====
Bash est un interpréteur de script.

##Basic commands

###Directories
``` cd mydir ``` : change current directory to mydir

``` mkdir mydir ``` : create a new directory called mydir

``` mkdir -p test1/test2/test3 ``` : create a new directory and subdirectories

``` rm -rf mydirectory``` : delete a directory

``` cp -r mySourceFolder/* myDestinationFolder  ``` : copy a folder

###Files

``` touch mypage.html ``` : create a new file called mypage.html

``` rm -rf mypage.html ``` : delete file mypage.html

``` cp myfile other/directory/newname ``` : copy a file

``` mv oldname newname ``` : rename a file/folder

``` cat myfile ``` : view myfile's content

``` echo "this is some content" > myfile.txt ``` : write 'this is some content' in myfile.txt (it creates myfile.txt if does not exist). 

``` ls ``` : show the files in the directory

``` ls -la ``` : show all the files in the directory (even the hidden ones)

###Working with vim

``` vim myfile ``` : opens myfile on vim, a console text editor
Once in vim you use `Esc` or `I` to switch between command or insert mode.  
Exit and save : `:wq`  
Exit no save : `:q`  

### To make a file executable:
```bash
chmod u+x file.sh        
```
You can then execute the file using the following command:
```bash
./file.sh
```

##Other commands

```grep -i 'the' demo_file``` : search "the" in demo_file

```grep -r 'ramesh' * ```: search for "ramesh" in all files

``` sort names.txt ``` : sort names.txt in ascending order

``` sort -r names.txt ``` : sort names.txt in descending order

``` shutdown -h +10 ``` : shutdown system in 10 minutes

``` shutdown -r now``` : reboot system now

``` ps -ef  ``` : give all active processus ids

``` kill -9 7243 ``` : Kill the processus which id is 7243

``` rm -i filename.txt ``` : remove filename.txt with a confirmation

``` ls ``` : 

``` ls ``` : 
