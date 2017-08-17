# Chapter 1
## Section 1.1.1 - Prerequisites
1 - Which website hosts the _Ruby gem_ for Ruby on Rails?  
> https://rubygems.org/  
    
2 - What is the current version number of Rails?  
> 5.1.3  

3 - As of this moment, how many total times has Ruby on Rails been downloaded?  
> 104,848,238  

## Section 1.3.2 - Rails server
1 - According to the default Rails page, what is the version of Ruby on your system?
> ruby 2.4.1p111 (2017-03-22 revision 58053) [x86_64-linux]

2 - What is the version of Rails?
> rails (5.1.3)

## Section 1.3.4 - Hello, world!
1 - Change the content of the hello action in Listing 1.8 to read “hola, mundo!” instead of “hello, world!”. 
> `def hello`  
    `render html: "hola, mundo!"`  
  `end`

2 - Show that Rails supports non-ASCII characters by including an inverted exclamation point, as in “¡Hola, mundo!”.
> `def hello`  
    `render html: "¡hola, mundo!"`  
  `end`

3 - By following the example of the hello action in Listing 1.8, add a second action called goodbye that renders the text “goodbye, world!”. Edit the routes file from Listing 1.10 so that the root route goes to goodbye instead of to hello (Figure 1.14).  
>Action on application_controller  

>`def goodbye`  
    `render html: "goodbye to a world"`  
`end`  

>New route

>`Rails.application.routes.draw do`  
  `root 'application#goodbye'`  
`end`  

##Section 1.5.3 - Heroku deployment, step two
1 - By making the same change as in Section 1.3.4.1, arrange for your production app to display “hola, mundo!”. 
>Action on application_controller  

>`def hola`  
    `render html: "hola, mundo!"`  
`end`  

>edit route

>`Rails.application.routes.draw do`  
  `root 'application#hola'`  
`end`   

2 - As in Section 1.3.4.1, arrange for the root route to display the result of the goodbye action. When deploying, confirm that you can omit master in the Git push, as in git push heroku.   
 >edit route

>`Rails.application.routes.draw do`  
  `root 'application#goodbye'`  
`end`

##Section 1.5.4 - Heroku commands
1 - Run heroku help to see a list of Heroku commands. What is the command to display logs for an app?  
>heroku logs

2 - Use the command identified in the previous exercise to inspect the activity on your application. What was the most recent event?  

>2017-08-15T23:22:59.976224+00:00 app[web.1]: I, [2017-08-15T23:22:59.976148 #4]  INFO -- : [6ba463ad-0896-4fd6-8e5d-0fdf14aa78bd] Completed 200 OK in 1ms (Views: 0.7ms)
2017-08-15T23:56:24.554413+00:00 heroku[web.1]: Idling
2017-08-15T23:56:24.554883+00:00 heroku[web.1]: State changed from up to down
2017-08-15T23:56:25.434516+00:00 heroku[web.1]: Stopping all processes with SIGTERM
2017-08-15T23:56:25.486659+00:00 app[web.1]: === puma shutdown: 2017-08-15 23:56:25 +0000 ===
2017-08-15T23:56:25.486690+00:00 app[web.1]: - Goodbye!
2017-08-15T23:56:25.486454+00:00 app[web.1]: - Gracefully stopping, waiting for requests to finish
2017-08-15T23:56:25.486747+00:00 app[web.1]: Exiting
2017-08-15T23:56:25.902822+00:00 heroku[web.1]: Process exited with status 0







