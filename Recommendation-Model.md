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
 "cast":"String",
 "description":"String",
 "duration":"String",
 "reviews":"String",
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
{"user":User,
"movieName":Movie
}
```

```
Genre:
{
"genreList":List<Genre>
}
```


```
Genretype:
{
"genre":Genre
"movie":Movie
}
```