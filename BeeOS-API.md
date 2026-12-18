# Using the API
BeeOS comes with it's own API, which replaces the Shell API used by CraftOS.  
If you want to use the BeeOS API, you must put the following line at the start of your program: `beeos = dofile("/beeos/beeos.lua")`

# getVersion(compare)
Returns the BeeOS version.  

Setting 'compare' to **true** returns the version as a whole number (see the table below).  
Setting 'compare' to **false** returns the version as a string.

Compare numbers:
- BeeOS v1.0.0: `1`
- BeeOS v1.1.0: `2`

# bWrite(text, text_color, bg_color, x, y)
Write a string to the screen at the specified **x** and **y** coordinates, with the specified **colors**.

# drawButton(text, x, y, color)
Draws a button at the specified **x** and **y** coordinates, with the specified color.  

Setting 'color' to "red" will turn the button red.  
Setting 'color' to "disabled" will turn the button gray.  
Setting 'color' to any other value will turn the button green.

# strSplit(string, match)
Returns a table of split items using string.gmatch().   
Setting 'match' to **nil** makes it use "%S+", which splits the string into words.

# readConfig(name)
Searches for the specified config file in `/beeos/cfg/`, and then returns the first line of the file it found.

# downloadFile(url, path)
Downloads a file to the specified path using http.get(), printing an error if it fails.

# getDir()
Returns the current directory, stored in `/beeos/tmp/dir`.

# setDir(dir)
Sets the current directory, automatically handling absolute/relative paths.

# resolve(dir)
Converts relative paths to absolute paths.  
Works almost the same as `shell.resolve()` in CraftOS.

# readFile(path,line)
_(Introduced in BeeOS v1.1.0)_  
Returns the contents of the file specified with 'path'.  
Setting 'line' to **true** returns only the first line of the file.

# writeFile(text,path,append)
_(Introduced in BeeOS v1.1.0)_  
Write the string specified with 'text' to the file specified with 'path'.  
Setting 'append' to **true** will append the string at the end of the file.