![](https://upload.wikimedia.org/wikipedia/commons/9/9f/Vimlogo.svg)

# Sponsored by vim.

This is a guide on how to use the webserver from the outside, and if you need to know anything from the inside.
We are using the express framework, the express object is called app which does all the messy stuff for us. 
its this btw `const app = express();`

Content is in order of what I think should be known, its not all necessary so press control f and type `juice` if you want to skip it and just see how to send a request.

There are two kinds of functions, one is a function that the webserver performs when it receives a request, the other is the function we call inside the function that receives the request. The webserver request ones all go through the app object.

For example,
```javascript
app.get('/login', function (req, res){
        login(res, req.query.email, req.query.password);

})
```
This is when the webserver receives a get request on the url `login`, it will call the function called login.

In the outer function we can see there is a callback function inside with the parameters req and res. Req stores the information about the request which is the parameters you pass into the url when you send the web request. This can be found through `req.query.x`, where x is the parameter. Res is the response stream, you can call `res.send()` to send content back to the stream that you received the request from.

In the example above, the url would look like `http://deco3801-universally-challenged.uqcloud.net/login?email=uce@gmail.com&password=a` this in action. The inner function here sends off `login(res, 'uce@gmail.com', 'a')` since the url has `email=uce@gmail.com` and `password=a`.
Login is an ugly function it was one of the first ones I wrote so I wont post it here but know that it works.

If you need to write anything, the functions that interact with the database are async and it blows. The best way I found to handle this is to do all of the async parts in the outer function and then send in the required objects into the nested function once they have completed assigning. This way you avoid a million call backs and having undefined variables that havent been assigned yet before you try to use them. The bottom functions are all done this way so copy those if you need to.

The final piece here before I do a summary on all the functions you should know is this:
```javascript
const getData = async () => {
  try {
    let response = await fetch('https://deco3801-universally-challenged.uqcloud.net/');
    if (response.ok) {
      console.log(response);
      let juice = await response.text();
      console.log(juice);
    } else {
      alert("HTTP-Error: " + response.status);
    }
  } catch (error) {
    console.error(error);
  }
};
```

The fetch function can be set to do GET or POST requests, currently all of our stuff is set to get requests to make it easy however if you need to implement post (which some things like registering should be but arent) then here is this https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API, it is XMLHTTP (https://www.w3schools.com/xml/xml_http.asp) or, AJAX (https://www.w3schools.com/xml/ajax_intro.asp) whatever you want to call it. It just means that you can asynchronously receive and send data, usually used to update the state of something in javascript. In our case when you need to search for something you can get the result and do something with it WITHOUT having the re-render the entire page (i think idk how react works).

Anyway for what you probably actually want to know, here is the collection of all the URLs you can query with a description of what they do and what parameters you need to give them. Some bonuses at the end if you need to check things.

The formatting is as follows, 

Function name

Url

Params

Returns

Brief description if its not self explanatory

Insert the urls below into the fetch request code above to call it from the app. You copy paste the url and write the params after it FOR EXAMPLE, if I want to call register which requires the params name, email, password, type, school and classnum I would type this, 
`http://deco3801-universally-challenged.uqcloud.net/register?name=johann&email=johann@gmail.com&password=superscret!!!&type=student&school=uq&classnum=22`

***


**The index**
`http://deco3801-universally-challenged.uqcloud.net/`

No params

You can just use this to test that you are getting a response if you need to, it will just return the string '`universally challenged api`'.

***

**Register**
`http://deco3801-universally-challenged.uqcloud.net/register`

Params:
* name
* email
* password
* type - if they are a student or a teacher
* school
* classnum - this is an array, if you want to add more classes to one user add them with commas eg classnum=1,2,3,4

Returns: a string saying the registration completed

Use for registering a student

***

**Login**
`http://deco3801-universally-challenged.uqcloud.net/login`

Params:
* email
* password

Returns: a string if the user has logged in with if they are a student or a teacher, otherwise nothing happens

***

**Book**
`http://deco3801-universally-challenged.uqcloud.net/book`

Params:
* bookTitle
* bookCoverLink - this was going to be the path on our uq vm to the bookCover, we are yet to do this and it will prob change
* school
* classID
* res

Returns: the bookID

***

**createPage**
`http://deco3801-universally-challenged.uqcloud.net/createPage`

Params:
* id - the ID of the book

Returns: the pageID 

This creates a new page in a book, the page ID is auto incremented and returne

***

**addDetails**
`http://deco3801-universally-challenged.uqcloud.net/addDetails`

Params:
* bookID
* pageID 
* sID
* role

Returns: nothing  

This adds a creator to a page

***

**getBook**
`http://deco3801-universally-challenged.uqcloud.net/getBook`

Params: 
* bookId

Returns: book object

Returns the book with the supplied ID

***

**getPage**
`http://deco3801-universally-challenged.uqcloud.net/getPage`

Params:
* bookId
* pageId

Returns: Page object with pageId in bookId

Gets a page from a book

***

**getCreator**
`http://deco3801-universally-challenged.uqcloud.net/getCreator`

Params:
* bookId
* pageId

Returns: the creators object for a page in a book

Gets the creators from a page in a book

***

**getPages**
`http://deco3801-universally-challenged.uqcloud.net/getPages`


Params:
* bookId

Returns: the pages of a book with that bookId

Used to get all the pages of a book

***

**getClassBooks**
`http://deco3801-universally-challenged.uqcloud.net/getClassBooks`

Params:
* classId
* school

Returns: all the books that class has their ID on at that school

Used to get all books from a class if we need to filter by that

***

**getSchoolBooks**
`http://deco3801-universally-challenged.uqcloud.net/getSchoolBooks`

Params:
* school

Returns: all of the books

***

**getClassStudents**
`https://deco3801-universally-challenged.uqcloud.net/getClassStudents`

Params:
* classId

Returns: all the users that are in that class, format is an array of arrays where [0] is student ID and [1] is student name

***

**addImageToCreator** THIS IS A POST REQUEST!!!!!
`https://deco3801-universally-challenged.uqcloud.net/addImageToCreator`

Params:
* bookId
* pageId
* studentId
* image

Returns: nothing I think it just adds the base 64 img string to db

***

**getRole**
`https://deco3801-universally-challenged.uqcloud.net/getRole`

Params:
* bookId
* pageId
* studentId

Returns: students role

***

**getSchools** 
`https://deco3801-universally-challenged.uqcloud.net/getSchools`

Params:
* none

Returns: all the schools

***

**deleteBook** 
`https://deco3801-universally-challenged.uqcloud.net/deleteBook`

Params:
* bookId
Returns: deletes the book and tells u its gone but its just a console log

***

**getName** 
`https://deco3801-universally-challenged.uqcloud.net/getName`

Params:
* sId

Returns: the student name if you only have the persons student id

***

**deleteCreator** 
`https://deco3801-universally-challenged.uqcloud.net/deleteCreator`

Params:
* studentId
* bookId
* pageId

Returns: a string that says its done or that the creator was never there, either way it doesnt exist

***

**getMyBooks** 
`https://deco3801-universally-challenged.uqcloud.net/getMyBooks`

Params:
* studentId

Returns: all of the books this student has contributed to

***




Ok thats all of the URLs you can call, if you arent receiving the data back from the function you call and you think you should be tell me (Johann!!!!!!!!) and ill go and fix that because I think I missed a few actually sending the data back, its a 2 min job they all do the right thing internally its just that for testing we werent sending it back because we werent up to that yet.


Everything below this is unnecessary but useful if you are playing with it or writing something yourself.

Before accessing the UQ hosted machine, you'll need to be on the UQ network. Follow the instructions on "How to connect" from this [link](https://my.uq.edu.au/information-and-services/information-technology/working-remotely/vpn-virtual-private-network?fbclid=IwAR3W4lqwWiyDtcbrAe8EDuuYJxC9A86JlmxwG7Pm1AsCLt33AqBHSlI7PTg). Once using UQ's VPN, ssh into s0000000@deco3801-universally-challenged.zones.eait.uq.edu.au adding your student number at the front.

Once you ssh into our UQ hosted machine,
* nodejs is located at `/var/www/nodejs`
* to start the server type `node app.js`
* if you want to start the server as a background job to continue using your terminal window, type `forever start app.js &`
* to check if there are any background jobs type `jobs`
* to bring a job to the foreground of your terminal type `fg jobnum` , the only job we would have is the server so itl always be 1
* to enter mongo shell type `mongo` anywhere
* our two databases in mongo are called `login` and `books`, to enter them type `use login` or `use books`
* to our table in `login` is called `details` and our table in `books` is called `book`
* to see the data type `db.table.find().pretty()` where `table` is the table inside the database you are `use`ing
* You can enter databases that dont exist and also tables that dont exist so make sure you have gone to the right place
* if you want to find a specific thing type db.table.find({key:value})
* if you need to restart node or mongo you can use `sudo systemctl service` commands however I havent needed to do this once so you are probably looking in the wrong place however if you have to you have to so do your worst