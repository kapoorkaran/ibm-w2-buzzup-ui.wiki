```
User:
{
 "userName":"String",
 "city": City,
 "movies":List<Movie>
}
```
```
City:
{
 "cityName":"String",
 "movieList":List<Movie>
}
```




```
Movie:
{"movieName":"String",
 "releaseDate":"LocalDate",
 "ratings":"float"
 "userList":List<User>
}
```
```
Release:
{"city":City,
 "movieName":Movie
}
```
```
Watched: 
{"userWatched":"boolean",
"movieName":Movie
}```

```
Genre:
{
"genreList":List<Genre>
}```

```
Genretype:
{
"genre":Genre
"movie":Movie
}```