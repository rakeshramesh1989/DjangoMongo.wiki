Welcome to the DjangoMongo wiki!


This is a simple project created using django1.5 in order to integrate mongodb with django
Django Mongodb engine was used in this project to Integrate MongoDB with Django 

1) Download MongoDB  and install it  using the steps specified from the following link 

   http://docs.mongodb.org/manual/tutorial/

2)Follow the steps specified  in the following link to download Djaono MongoDB engine 

  http://docs.mongodb.org/manual/tutorial/

3)Download this django project  from the link 

  https://github.com/rakeshramesh1989/DjangoMongo/wiki/_new

4)Start the djano server 

5) Start the Mongo server using the following command - mongod 

6)Open django terminal and use the following commands to insert data 
  from quiz.models import Post
 post = Post.objects.create(title='Hello MongoDB!',text='Just wanted to drop a note from Django. Cya!',tags=   ['mongodb', 'django'])


7) Open Mongo terminal using the command mongo .Type the following command 
          `**show dbs ** -   List the database 
           **use quiz_project** - name of  the database used in our project .
          **show collections**   - Lists the collections/models in our project 
          **db.quiz_post.find()**  - Lists the data inside post model . 
          example output - { "_id" : ObjectId("55b112cf4a838a219ec0ff1d"), "text" : "Just wanted to drop a note from >   Django. Cya!", "tags" : [ "mongodb", "django" ], "comments" : [ ], "title" : "Hello MongoDB!" } `



