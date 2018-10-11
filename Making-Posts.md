# Making Posts

***
There is a way to make posts that appear on the homepage [see 2016] (http://www.mlsb.ca/website/2016). The posts summaries are automatically generated and a picture is chosen from the page. 

### Adding a post
To add a post create a YYYYMMDD_TITLE.html under api/templates/website/posts/<YEAR>/ folder. The start is the date the post will be made. Checkout post_template.html for the outline of the post.

### Adding a picture
Pictures for posts can be added to api/static/pictures/posts/FILENAME.png. 

### Some issues
The code for this is pretty flaky and special characters can cause issues. I would just recommend keeping them simple and limit the number of photos you use

### Post not Appearing
Make sure to deploy to [Heroku](Heroku#pushing-and-deployment)