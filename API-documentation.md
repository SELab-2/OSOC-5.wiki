To run the API locally, clone this repository on your computer. 
Next, set up the back-end docker container with the following commands: 

`cd be/docker/` 

`docker-compose up --build` or `docker-compose up -d --build` to run it in the background. Note that running the docker container in the foreground allows you to see the docker logs.

Please refer to the [docker](https://docs.docker.com/) and [docker compose](https://docs.docker.com/compose/) documentation if needed.

You should now be able to surf to `http://localhost:8000/` in your browser or use a cli tool such as [httpie](https://httpie.io/) to view the API.

The API is built using [Django Rest Framework](https://www.django-rest-framework.org/) which allows for easy and intuitive navigation. The API is also fully hyperlinked so you can click through every step of the workflow. In the upper right corner you will also see the current possible actions you can take on the current endpoint. On some pages there will also be a form which you can fill in to create or update an object.

To view the API in an interactive UI environment, head to `http://localhost:8000/swagger/`. This automatically generated page makes it very easy to see all API endpoints at once. We used [swagger](https://swagger.io/) and [drf-yasg](https://drf-yasg.readthedocs.io/en/stable/readme.html) for this.

When finished, shut down the docker container by pressing `ctrl+C` in the terminal or typing the following command when running it in the background:

`docker-compose down`

To remove the data you have created use the following command:

`docker-compose down --volumes`