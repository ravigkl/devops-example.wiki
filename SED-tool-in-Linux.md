[Reference](https://www.cyberciti.biz/faq/how-to-use-sed-to-find-and-replace-text-in-files-in-linux-unix-shell/)

Find and replace text within a file using sed command

The procedure to change the text in files under Linux/Unix using sed:

    Use Stream EDitor (sed) as follows:
    sed -i 's/old-text/new-text/g' input.txt
    The s is the substitute command of sed for find and replace
    It tells sed to find all occurrences of ‘old-text’ and replace with ‘new-text’ in a file named input.txt
    Verify that file has been updated:
    more input.txt

Let us see syntax and usage in details.
Syntax: sed find and replace text

The syntax is:
sed 's/word1/word2/g' input.file
## *bsd/macos sed syntax#
sed 's/word1/word2/g' input.file > output.file
sed -i 's/word1/word2/g' input.file
sed -i -e 's/word1/word2/g' -e 's/xx/yy/g' input.file
## use + separator instead of / ##
sed -i 's+regex+new-text+g' file.txt

The above replace all occurrences of characters in word1 in the pattern space with the corresponding characters from word2.
Examples that use sed to find and replace

Let us create a text file called hello.txt as follows:
$ cat hello.txt
The is a test file created by nixCrft for demo purpose.
foo is good.
Foo is nice.
I love FOO.

I am going to use s/ for substitute the found expression foo with bar as follows:
sed 's/foo/bar/g' hello.txt

Sample outputs:

The is a test file created by nixCrft for demo purpose.
bar is good.
Foo is nice.
I love FOO.