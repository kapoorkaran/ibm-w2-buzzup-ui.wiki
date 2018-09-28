```
User:
{
 "userName":"String",
 "city":"String",
 "moviesWatched":"String[]"
}
```
```
City:
{
 "cityId":"String",
 "movieList":"List<Movie>",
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