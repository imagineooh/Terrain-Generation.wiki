Welcome to the Terrain-Generation wiki!

This project works on the basis of simulating a pseudorandomly generated world, implementing noise for every part of the map (from the terrain to the water map) and simulates basic erosion and sediment deposition. The code is relatively simple to follow, as it uses basic Np arrays and plots them on a 3d graph as well as 2d.

For any bugs, such as a flat world or simply no world, I recommend simply reruning the code. In the case of major holes in the world, it is because the lake map has too much influence (seen as a multiplication of a float between 0 and 1). Parameters that can be changed are the octaves, even though I personally recommend to have at least 10 for a decent result, as well as the sediment deposition (also a float value between 0 and 1) to have more or less valleys.


I am working on a library for the code. Just as a disclaimer: 

* The library does not upadate how the code functions, but I did clean it up so that it is clearly visible. Comments have as well been simplified. Library Implementations shows how to make the code function properly.

* Even though the library is practical, I still recommend to check out the original code as, personally, I prefer it and is the basis for all the other codes in the project. You also have possibilities to mess around with data structures and implement lines of code that are commented with """""".

* The planned library is to be out by June 2025

* A fully downloadable (not only sources root type) library is in the making, estimated by august 2025

What you need to run this code:
* Having python 3.6 or higher (3.8 or higher is recommended)
* Numpy, Matplotlob, Scipy Image and Random installed
* When the librairy will be out, Libary and the wished implementations file are to be placed in the same folder (or project)!


## AS OF MARCH 2026

The project is once again ongoing, this time exploring the possibilities of memory allocation in large arrays that are simulated real time.
A newly revised version is set for Late-August 2026, the new version implementing:
* More precise water erosion that is more physically realistic
* Sediment bug fixes
* Performance increase

A later version, possibly set for mid 2027 will focus on:
* Ecosystems
* Better 3D rendering
