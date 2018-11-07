# Project Design with UML diagram and description <br/>
## Human Users UML Diagram:<br/>
![](https://github.com/heylch/cs5200_project/blob/master/user.png)
## Domain Objects UML Diagram:<br/>
![](https://github.com/heylch/cs5200_project/blob/master/domain_object.png)
## Human Users and Domain Objects UML Diagram:<br/>
![](https://github.com/heylch/cs5200_project/blob/master/user_object.png)
# Description:<br/>
## Relations among Human Users<br/>
* Readers could follow bookstore.
* Readers could follow publishers.
* Bookstore users can buy books from publishers.
* Readers can buy books from publishers.
## Relations between Human Users and Domain Objects<br/>
* Reader could create/edit/delete a booklist.
* Reader could review information of books.
* Reader could launch transactions with bookstores.
* Reader could create/edit/delete a review.
* Reader could rate authors.
* Publisher could upload draft/preview version of books.
* Publisher could review information of books.
* Publisher could create/edit/delete booklists for their published books.
* Publisher could launch transactions with bookstores.
* Publisher could rate author.
* Bookstore could review information of books.
* Bookstore could create/edit/delete booklists for their on-sale books.
* Bookstore could launch transactions with publishers.
* Bookstore could rate author.
## Relations among Domain Objects<br/>
* A Book can be contained in a Booklist.
* A Book could have many Transactions.
* A Book could have many Reviews.
* A Booklist could contain lots of Books.
* A Booklist could have many Reviews.
* A Author could have many Reviews.
* A Author could be involved into Transactions.
* A Reviews can be constrained by a Author.
* A Reviews can be constrained by a Book.
* A Reviews can be constrained by a Booklist.

