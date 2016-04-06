Welcome to the IMDBNet wiki!

To get movie data, just do


`using IMDBNet;`

`static void Main(string[] args)`
`{`
   `IMDBNet imdbNet = new IMDBNet();`
   `IMDBMovie = imdbNet.GetIMDBMovie("MOVIE TITLE HERE");`
`}`
