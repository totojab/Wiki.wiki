#SQL
-----
SQL (Structured Query Language) est un langage informatique normalisé servant à exploiter des bases de données relationnelles. La partie langage de manipulation des données de SQL permet de rechercher, d'ajouter, de modifier ou de supprimer des données dans les bases de données relationnelles.

##First steps

There are two main ways of managing a database: SQL or NoSQL.

####Tables
SQL stores data into tabs. For instance, here is a tab that we would have named 'person':

id | firstName | lastName | age | hairColour  
--- | --- | --- | --- | --- 
1 | Toto | Jab | 21 | brown  
2 | Fabien | Barthez | 44 | NULL  
3 | Thiago | Motta | 33| black  


To create such a table: 
```SQL
CREATE TABLE person (
  id int(1,1),
  firstName nvarchar(200),
  lastName nvarchar(200),
  age int (1,1),
  hairColour varchar(200)
)
```

The main principle is to store each information once only. 

#### Joining person table with adress table: 
id | firstName | lastName | age | hairColour     with    
id(address) | street | number | ZIP | id_person  

The id_person is named the FK (Foreign Key). To have the intersection: 

```SQL
SELECT *
FROM person 
INNER JOIN adress
ON person.id = adress.person_id
```
'*' is telling that we want all the fields of both tabs for the lines in the intersection.
This way of doing is good for (1,n) related data: here, each person can have several addresses, and each address is supposed to be for one person. It can also be useful to LEFT JOIN or RIGHT JOIN.

For (n,n) related data, both tables aren't enough to describe their relation, so we need a third one called a relation table. It is a two column table matching the ids by pair: it makes all the bonds between both tables.

####NoSQL

Here the philosophy is opposite: we have to duplicating data.
The examples of Facebook, with the posts which are big JSON objects, in which are stored all the comments, whatever are their number of properties. We don't care here of collecting all the comments of the different posts in a table.


