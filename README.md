1. Query all columns for all American cities in the CITY table with populations larger than 100000. The CountryCode for America is USA
select * from city where population > 100000 and countrycode = 'usa';
2. Query the NAME field for all American cities in the CITY table with populations larger than 120000. The CountryCode for America is USA
select name from city where population > 120000 and countrycode = 'usa';
3. Query all columns (attributes) for every row in the CITY table.
select * from city;
4. Query all columns for a city in CITY with the ID 1661.
select * from city where id = 1661;
5. Query all attributes of every Japanese city in the CITY table. The COUNTRYCODE for Japan is JPN.
select * from city where countrycode ='jpn';
6. Query a list of CITY and STATE from the STATION table.
select city, state from station;
7. Query a list of CITY names from STATION for cities that have an even ID number. Print the results in any order, but exclude duplicates from the answer.
select distinct(city) from station where id%2=0;
8. Find the difference between the total number of CITY entries in the table and the number of distinct CITY entries in the table.
select (count(city) - count(distinct city)) as difference
from station;
9. Query the list of CITY names starting with vowels (i.e., a, e, i, o, or u) from STATION. Your result cannot contain duplicates.
select distinct(city) from station 
where city regexp '^[aeiou]';
10. Query the list of CITY names ending with vowels (a, e, i, o, u) from STATION. Your result cannot contain duplicates
select distinct(city) from station 
where city regexp '[aeiou]$';
11. Query the list of CITY names from STATION which have vowels (i.e., a, e, i, o, and u) as both their first and last characters. Your result cannot contain duplicates.
select distinct(city) from station 
where city regexp '^[aeiou]' and city regexp '[aeiou]$';
12.Query the list of CITY names from STATION that do not end with vowels. Your result cannot contain duplicates.
select distinct(city) from station 
where city not regexp '[aeiou]$';
13. Query the list of CITY names from STATION that either do not start with vowels or do not end with vowels. Your result cannot contain duplicates
select distinct(city) from station 
where city not regexp '^[aeiou]' or city not regexp '[aeiou]$';
14.Query the list of CITY names from STATION that do not start with vowels and do not end with vowels. Your result cannot contain duplicates
select distinct(city) from station 
where city not regexp '^[aeiou]' and city not regexp '[aeiou]$';
15. Query the Name of any student in STUDENTS who scored higher than  Marks. Order your output by the last three characters of each name. 
If two or more students both have names ending in the same last three characters (i.e.: Bobby, Robby, etc.), secondary sort them by ascending ID
select name from students
where marks > 75
order by substr(name, -3), id asc
16.Query the average population for all cities in CITY, rounded down to the nearest integer
select round(avg(population), 0) from city;
17. Write a query identifying the type of each record in the TRIANGLES table using its three side lengths. Output one of the following statements for each record in the table:
•	Equilateral: It's a triangle with  sides of equal length.
•	Isosceles: It's a triangle with  sides of equal length.
•	Scalene: It's a triangle with  sides of differing lengths.
•	Not A Triangle: The given values of A, B, and C don't form a triangle.

select 
case
    when (a+b <= c or b+c <= a or a+c <= b) then 'not a triangle'
    when (a=b and b=c) then 'Equilateral'
    when (a=b or b=c or c=a) then 'Isosceles'
    else 'scalene'
end
from triangles;
