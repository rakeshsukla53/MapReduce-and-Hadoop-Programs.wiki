Map Reduce concept is really great if could analyze your big data and write programs. But the problem is not every time you have write your map reduce programs, some problems can be easily managed using simple Linux commands or python code. 

**http://txt2re.com/** website like this can easily help you to write your python code for comparing a comparing the particular string. 

for example, 

1 - If you have found how many times particular page is accessed in the website. You're given a web log file and you need to write a map reduce program for it. Rather than writing a complete map reduce program you can simply use the Linux grep. 

cat access.log | grep "/assets/js/the-associates.js" > hits.txt 

the number of lines of hits.txt is actually the total number of times the page is accessed.

2- Find the number of times a particular IP address is accessed for example 10.99.99.186

cat access.log | grep "10.99.99.186" > hits1.txt 

the number of lines of hits1.txt will give you the total number of times that particular IP address is accessed.

# DIFFERENCE BETWEEN DOUBLE QUOTES AND SINGLE QUOTES

string = " "Rakesh" "  --> This is error because you can't use the two double on the same string

string = ' "Rakesh" ' ---> this will work for you if you want to save the data in this format