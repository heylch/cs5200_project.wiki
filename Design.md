# Project Design with UML Diagram and Description <br/>
## Human Users UML Diagram:<br/>
![](https://github.com/heylch/cs5200_project/blob/master/user.png)
## Domain Objects UML Diagram:<br/>
![](https://github.com/heylch/cs5200_project/blob/master/domain_object.png)
## Human Users and Domain Objects UML Diagram:<br/>
![](https://github.com/heylch/cs5200_project/blob/master/user_object.png)
# Description:<br/>
## Relations among Human Users<br/>
* Relations among Human Users
* Readers could follow bookstore. 
* Readers could follow publishers. 
* Bookstore users can buy books from publishers. 
* Readers can buy books from bookstore. 
## Relations between Human Users and Domain Objects<br/>
* Reader could create /delete/share a booklist. 
* Reader could add/delete books to a booklist 
* Reader could review information of books. 
* Reader could buy book from bookstores associate with transactions.
* Reader could review his/her transactions between bookstores.  
* Reader could create/edit/delete a review for books or booklists. 
* Reader could explore new published books
* Bookstore could review information of books. 
* Bookstore could create /delete/share category booklists. 
* Bookstore could add/delete only their on-sale books to a category booklist. 
* Bookstore could buy books from publisher associate with transactions. 
* Bookstore could review its transactions between publishers and readers. 
* Bookstore could explore new published books
* Publisher could publish new books. 
* Publisher could review information of books. 
* Publisher could create/delete category booklists. 
* Publisher could add/delete only their published books to a category booklist. 
* Publisher could review transactions about books sold to bookstore. 
* Publisher could explore new published books

## Relations among Domain Objects<br/>
* A Book can be contained in a Booklist. 
* A Book could have many Transactions (associate domain). 
* A Book could have many Reviews. 
* A Booklist could contain lots of Books. 
* A Booklist could have many Reviews by different user. 
* A Reviews can be constrained by a Book. 
* A Reviews can be constrained by a Booklist.

