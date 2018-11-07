Chuhan Liu, Jian Cui <br/>
# Description<br/>
This project is a website for IT books. Compared with those common books shopping websites, we want to create a website just for IT books and pay more attentions on the communications between readers. We encourage our general users(readers) write their own books reviews and comments to book authors, so that those new readers can find books fit them well according to this reviews. Moreover, readers can also create their private collections of books or share their booklist to other users. We think this is a good and fast way for learners to get a better understanding in a particular field if they can get some good books in different levels. Besides general users, we also invite publishers to our website. They can also communicate with readers about different books and authors and show their published books to readers. For academic purpose, a very innovative feature we design for publishers is that we allow publishers to upload some draft or preview version of books, so that readers can read them before they decide to buy or just read for free. At last, our website also has the common shopping feature. Bookstores can register as bookstores on our website. User can see what books are on sale in different bookstores and buy books from bookstores directly on the website. What’s more, bookstores can also buy books from publisher users on our website.
# Problem Statement<br/>
With the growth of computing ability and the huge amount of data we collected, technologies in IT field are bursting in the past decade. A lot of old theories can be implemented well on people’s life in the real world, besides this, many new technologies come out and replace old ones every year. Every IT engineer need to keep studying so that they can catch the speed of growth of the field. As we known, most of engineers learn new knowledge and skills from books and buy them from Amazon. However, huge shopping websites like Amazon always sell a lot of kinds of goods, they don’t just focus on books in IT field. Sometimes it is hard for a engineer to find a book on those shopping website if his/her working field is not popular or the book doesn’t have new publish version for years. Moreover, when we go throw the reviews of IT books on Amazon, we found out that unlike other goods used in daily life there is very limited numbers of reviews for IT books on Amazon and other shopping websites. Then it is very hard for learners choosing books fit them well. Besides, above problems, like open-source projects, many publishers and authors are also willing to share a draft or free version of their books. But most of these online previews are on author’s personal websites or publishers’ websites, it is very inconvenient for readers to search and find, especially when they want to search a collections of free online version for a particular field.

# Proposed Solution<br/>
Our website contains the information of all most all IT books in the world written in English. Every user can write their own reviews for each book. They can also give comments/reviews for a particular book author. According to this reviews, other users and learners can easily find out which book fits their needs well and which author whose writing style they may like. Users can also create their own book lists and share it to other users. They can make reviews on their own book lists and other users can also make reviews on those book lists shared by other users. We think it is a very good way to increase the contact between readers and learners, and book lists based on different field can also help users start from beginner to expert in that field. Besides normal reader users, we also allow publisher to register as a book publisher user in our website. Publishers can publish draft version or preview version of books on our website, and they can also create their own book lists for published books. General reader users can follow publishers to get the latest news of new published books. Bookstore is another main user for our website. Bookstore can show their on-sale IT books for general users. They can also create different book lists based on categories. General users can buy books from bookstores and publishers can sell their books to bookstore.
# Potential APIs We May Use <br/>
IT BookStore API <br/>
https://api.itbook.store/#api-books <br/>
We’ll use this API to fetch all data about published IT books. We’ll use the data returned by this api to create records in tables in our database such as book table and author table. Besides, we’ll also integrate this api to our website. We will create a book search bar in our website, so that users can also search books they want according to different key words.
# Potential Domain Object<br/>
* Book
* BookList
* Author
* Transaction
* Reviews
* Transaction
* Potential Human Users
* Administrator
* General User(Reader)
* Publisher
* Bookstore
# Goals the User Could Accomplish<br/>
Reader: Review books information. Review author information. Create/edit/remove their own book lists. Write/edit/delete reviews for books, authors and book lists shared by other readers. Read draft/preview version uploaded by publishers. Follow publisher to get information of books publishers published. Buy books from bookstores.<br/> <br/>
Publisher: Review books information. Review author information. Create/edit/remove their published book lists. Write/edit/delete reviews for books, authors and book lists shared by other readers.Create/delete draft/preview version of books. Edit information for books that published by itself. Sell their published books to bookstores.<br/> <br/>
Bookstore: Review books information. Review author information. Create/edit/remove their book lists for books on sale. Write/edit/delete reviews for books, authors and book lists shared by other readers. Buy books directly from publishers. Sell books to readers.
# Relations among Human Users<br/>
* Readers could follow bookstore.
* Readers could follow publishers.
* Bookstore users can buy books from publishers.
* Readers can buy books from publishers.
# Relations between Human Users and Domain Objects<br/>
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
# Relations among Domain Objects<br/>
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

