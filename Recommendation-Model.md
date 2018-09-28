```
User:
{"emailId":"String",
 "password":"String",
 "userMobile":"String",
 "userName":"String",
 "userGender":"String",
 "age":"String",
 "city":"String",
 "fburl":"String",
 "twitterurl":"String",
 "prefLang":"String[]",
 "movieGenre":"String[]",
 "eventCategory":"String[]",
 "userRole":"String"
}
```
```
City:
{"movieList":"List<Movie>",
 "theatreList":"List<Theatre>"
}
```




```
Movie:
{"movieName":"String",
 "description":"String"
 "cast":"String",
 "language":"String",
 "genre":"String",
 "releaseDate":"LocalDate",
 "duration":"String",
 "reviews":"String",
 "ratings":"float",
 "movieEvents":"List<MovieEvents>",
 "backGroundPoster":"String",
 "cardPoster":"String",
 "theatres":"List<Theatre>" 
}
```
```
Release:
{"releaseDate":"LocalDate",
 Movie:{"movieName":"String"}
}
```
```
Watched: 
{"userWatched":"boolean",
 Movie:{movieName:"String"}
}```

```
Genre:
{
"genreList":"List<Genre>"
}```

```
Genretype:
{
"genreName":"String",
movie:{"movieName":"String"}
}```