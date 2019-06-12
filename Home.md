Express Install

1. Create JSON Package

#npm install -y 

2. Install Express

#npm i express

Under Express Folder create new file

index.js

3. Application always listens, so we do have to iniate app variable

app.listen();

we should define the specif port

const PORT=process.env.PORT || 5000;

Application should listen to specific port 

#app.listen(PORT, () => console.log('Server started on port ${PORT}'));
So we would like to start server
#cd Express
start Server 
# node index


#to create get request
app.get('/',(req,res) => {
	res.send ('<h1> Hell World'</h1>);
});

nodeman package that will always listen to server

#npm i -D nodemon


Handling request we can do in the follwoing way

app.get(),app.post(),app.put(),app.delete()

We can parse incoming data with the body parser 


app.get ('/', function (req,res) {
Fetch from database 
return JSON
}

Run the following command
#npm init  //package.json is  added



 
When I am running on twice the following command 

# node index

Getting the following error:
Error: listen EADDRINUSE: address already in use :::9999
To kill the following process
Run the following command:
#taskkill /F /IM node.exe	 //kill the process


Middleware functions are functions, that get access to the function (req,res)

For each request we would like to add date/time:
For that reason we have to install moment package
//This package is added date format for each request
#npm i moment

//To Request Date & Time is added
var url = req.protocol + '://' + req.get('host') + req.originalUrl+moment().format();




 
JADE EXPRESS

A template engine enables you to use static template files in your application. At runtime, the template engine replaces variables in a template file with actual values, and transforms the template into an HTML file sent to the client. This approach makes it easier to design an HTML page.
Some popular template engines that work with Express are Pug, Mustache, and EJS
Note: Jade has been renamed to Pug. You can continue to use Jade in your app, and it will work just fine. However if you want the latest updates to the template engine, you must replace Jade with Pug in your app.

After the view engine is set, you don’t have to specify the engine or load the template engine module in your app; Express loads the module internally, as shown below (for the above example).
app.set('view engine', 'pug')

Create a Pug template file named index.pug in the views directory, with the following content:
html
  head
    title= title
  body
    h1= message

Then create a route to render the index.pug file. If the view engine property is not set, you must specify the extension of the viewfile. Otherwise, you can omit it.
app.get('/', function (req, res) {
  res.render('index', { title: 'Hey', message: 'Hello there!' })
})

When you make a request to the home page, the index.pug file will be rendered as HTML.
Note: The view engine cache does not cache the contents of the template’s output, only the underlying template itself. The view is still re-rendered with every request even when the cache is on.
 
We are going to implement following API calls –
Method	URL	Action
GET	/todos	Retrieve all todos
GET	/todos/search/bug	Search for todos with ‘bug’ in their name
GET	/todo/1	Retrieve todo with id == 1
POST	/todo	Add a new todo
PUT	/todo	Update todo with id == 1
DELETE	/todo	Delete todo with id == 1


 
В данный момент мы используем статические данные для отображения информации о пользователе в формате JSON при обращении к конечной точке API при помощи запроса по методу GET.  В этом руководстве мы настроим базу данных MySQL для хранения данных, подключимся к ней из нашего приложения Node и добавим в API возможность использования методов GET, POST, PUT и DELETE для завершения реализации полноценного API.

