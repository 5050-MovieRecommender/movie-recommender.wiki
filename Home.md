Welcome to the movie-recommender wiki!

6	IMPLEMENTATION IN PYTHON
6.1	Functions 
exit_if_file_is_not_found(filename) :
This is a function that checks if a file being accessed exists, and closes the program if it doesn't. It is used each time a file is loaded.
exit_if_data_are_not_found() :
Calls the exit_if_file_is_not_found function for all needed files.
get_user_movie_id() :
This function gets, checks and validates the user input for the IDs of movies he rates. While the input is not valid, the function asks for new input in a loop. If the input is valid, it returns it.
get_user_rating(TAINIA) :
This function gets, checks and validates the user input for the rating of movies he rates. While the input is not valid, the function asks for new input in a loop. If the input is valid, it returns it.
newUser(ratingsmatrix) :
This function creates a new user and prompts him/her to rate 20 movies. It reads movies from a file that contains the movies sorted by popularity (number of votes) and then presents to the user a list of 20 movies each time: 10 movies from the top of the list and 10 random choices. The user can pick a movie by ID and rate it (using get_user_movie_id and get_user_rating functions) or refresh the list.
myBestMovies(me,N) :
This function retrieves the N best rated movies for a given user.
correlation(u,v) :
Finds the Pearson correlation between two users.
 
userPairSimilarity(user1, user2) :
Returns the similarity between two users, by checking their common movies and using the above correlation function.
nearestNeighbourPredictions(user, K) :
This function calls the userPairSimilarity function for the active user and all other users. Then it uses the K most similar users and their ratings to predict a rating that the active user would give for all the movies in our dataset. It returns an array that contains all movies and their predicted rating.
finalNRecommendations(user, N) :
This function takes the predicted ratings array calling the above function, sorts it in descending order (best rating to worst) and returns the N top ones, after droping all movies already rated by the active user.
RatingsNormalized(user) :
This function normalizes the ratings in the predicted ratings array in the range (0-5).
knnPersonality5050(genreSum, myItemDatabase, movieNum, genreNum, normalizedTable):
and
knnPersonality8020(genreSum, myItemDatabase, movieNum, genreNum, normalizedTable):
These functions take the normalized KNN ratings from RatingsNormalized and alter them based on the personality of the user, equally weighting KNN and personality in the first case and favoring the KNN in the second case. They return a new normalized table with revised ratings.
finalNRecommendationsPersonality(tab, user, N) :
Takes the new personality-based normalized rating tables and returns the N top movies.
 
6.2	Program Flow, Details And Explanation
Lines 8-9:
At first, the program gets its path name and directory to use for locating all the neccessary files regardless of the machine it's being run on.
Lines 12-16: 
The exit_if_file_is_not_found function is defined.
Lines 18-26:
The program then checks on what OS the program is run (by checking the os.name attribute) and sets a descriptor variable to "/" in the case of Posix, or "\\" otherwise, to ensure that the program will run on different platforms:
 
Lines 28-32:
Here the paths to the data needed by the program are defined, concatinating the directory string retrieved before (line 9), the descriptor variable ('\\' or '/' depending on the OS) and the file name. The files defined are:
movieLensFile: The u.data file from the movieLens database, containing the ratings of all users for all movies they have rated.
movieLensItemFile: The u.item file from the movieLens database, containing information about the movies such as name, actors and genres.
FiveFactorFile:
mostRatedFile: A file containing all movies sorted by the number of votes (most to least).
 
Lines 34-39:
Next, the program checks if the files defined above exist by calling the exit_if_file_is_not_found function for each file. If a file does not exist, the function aborts the program.
Lines 42-73:
If all needed files exist, the program defines the get_user_movie_id function. This function is used inside the newUser function that gets defined later, and gets/checks the user input for the movie id he wants to rate, inside a loop. If the input is valid the loop breaks and the function returns it, but it keeps asking for new input if:
a)The input has a '0' prefix (leads to failure if left unchecked)
 
b)The input is outside the [0,1682] range (valid movie IDs) and is not -1 (valid input - it is used to refresh the list)
 
c)The input is not an integer
 
 
Lines 75-107:
In the next lines, the function get_user_rating is defined. It asks the user to rate the selected movie and takes the name of the movie as an argument (in order to print it when asking for a rating). Like the previous function, it asks for input in a loop, which breaks only if the input is valid, otherwise it keeps asking. The input is considered not valid if:
a)The input has a '0' prefix (similar case to the one in the getUserRating function)
b)The input is not an integer:
 
c)The input is outside the [1,5] range (valid rating values):
 
 If the input is valid, it is returned.
Lines 109-255:
Next, the function newUser is defined. This function initiates a loop which repeatedly asks the user to rate movies from a list, until the user has rated 20 movies. The user can choose a movie from the list (by ID) to rate, or refresh the list by giving -1 as input.
After informing the user on what he needs to do, the function loads a pandas DataFrame (myRatedDatabese) containing all the movies available in descending order (most rated to least rated). It then defines a variable to be used as a counter for the number of movies rated (cnt) and enters a loop that is going to be terminated only when the counter is equal to 20. The movies are presented in the following fashion:
 
-Five integer variables are created, ii (used to mark the start of the section of the myRatedDatabase movies that the program is printing at any moment), jj (used to mark the end of it), icount (used to represent the row of the 20-row dataframe that the movie is going to be put in), jcount (used to represent the column of the dataframe we are handling at any moment - there are 2 columns, one for the movie ID and one for the movie name)  and cnt (used to count the number of rated movies). jj is always equal to ii+10.
-A new dataframe, named movList, with space for 20 elements and two columns (MOVIE_NAME and MOVIE_ID) is created, to hold the 20 movies that will appear on screen each time.
-The program enters a loop that ends only when cnt is larger than 20 (the user has rated 20 movies).
-In every iteration, the program puts movies in the [ii,jj] range of the myRatedDatabase dataframe in the even numbered elements of the movList dataframe (1,3,5...17,19).
-For the odd numbered elements of movList (2,4,6....18,20), random movies from the [ii,1682] range are used:
 
-When the movLIst is full, it is prented on screen and the user is asked to either select a movie id to rate or type -1 to refresh the list.
-User input is taken with the use of the get_user_movie_id function. Then, the program searched in movList for the selected movie id, and if it is not found it searches in the complete list of movies. If the movie id exists, the program asks the user to rate it with the use of the get_user_rating function.
Lines 229-234:
The myBestMovies function is defined. It simply sorts the movies rated by the user from highest to lowest rating and returns them.
Lines 238-244:
The correlation function, identical to the scipy function with the same name, meassures the Pearson correlation between two elements (users).
Lines 247-260:
The userPairSimilarity function is defined. It takes two user vectors (vectors that contain all movies and the ratings of a user for the movies this user has rated, or NaN if he hasn't rated a movie) representing two users, and returns the similarity between them. 
First, the two vectors are normalized using the mean rating for each vector. 
 
Then it finds the common movies between the two users. If they have rated no common movies, the function returns 0; otherwise, it collects the rating of each user for each of the common movies and calls the correlation function to return the correlation between them:
 
 
Lines 265-283:
Next is the definition of the nearestNeighbourPredictions function. It takes two arguments, the userID of the active user and  integer K, representing the number of neighbours we want to take into account.
First, a dataframe named similarities with a single column (labeled 'similarity') is created, which the program fills with the similarity of the active user with every other user in the database, calling the userPairSimilarity function for the active user and a different other user each time:
 
When the similarities dataframe is finished, it is sorted in descending order and only the first K elements ar kept (the similarities of the K most similar to the active user users) and saved in a dataframe named nearestNeighbours.
 
Lines 287-307:
In the next lines, the function finalRecomendations is defined. This is the function that will return the final results of the KNN predictions. It takes four arguements: The active user ID, the number N of the movies to recomend, the total number of movies (movieNum) and the total number of genres (genreNum).
-First, the function calls the nearestNeighbourPredictions function to aquire a dataframe named predictRating containing the predicted rating of the active user based on his/her nearest neighbours.
 
-Then it makes a list containing the IDs of the movies the active user has already rated, named moviesRated.
 
-Next it creates an empty list named noGenreList, and fills it with all the movies from the myItemDatabase dataframe that have no genre, by iterating through all the columns of each row in the myItemDatabase dataframe and counting the ones in the genre section (each genre for each movie has a value of one, if that movie belongs to that genre, or zero if it doesn't).
 
-The function then drops from the recomendation dataframe (predictRating) all movies contained in the moviesRated and noGenreList lists, meaning it removes all movies that have no genre or are already rated by the user.
 
-Then the predictRating dataframe is sorted in descending order (highest prediction to lowest) and only the N first elements are kept. Using the movie IDs of those N elements, their titles are retrieved from the myItemDatabase dataframe and those titles are returned as a list.
 
Lines 310-327:
Next a function named RatingNormalized is defined. This function takes the result of the nearestNeighbourPredictions function and normalizes their values, getting all ratings in the [1-5] range. Because the lowest predicted rating can also take negative values, this is done in the following manner:
 
-First the function gets the lowest and highest ratings on the predictRating dataframe (containing all movies with their predicted ratings) and stores them into a 'maximum' and a 'minimum' variables.
 
-Next, a variable b is defined, which is equal to 0 if the minimum value is not negative, and (-minimum) if it is negative. If the minimum value is negative, the function also changes the minimum variable to 0 and the maximum variable to maximum+|minimum|.
 
-This variable b is then added to each predicted rating in the predictRating dataframe, to bring all values above 0 (if they already were, b is equal to 0 so this has no effect). All ratings are then recalculated in the range [1,5] and then they are reversed so that the closer they are to zero the better the rating is considered.
 
-The revised predictRating dataframe is finally returned.
In line 383, the definitions end and normal program flow is continued. The exit_if_data_are_not_found function is called, and if the files needed exist, the program goes on and loads them into dataframes:
 
An active userID is also declared as 944 (this is the userID used for any new user, since userIDs 1-943 already exist) and a neighbour's variable, representing the number of nearest neighbours, we want the algorithm to take into account as 50 (lines 396-397).
Lines 399-1108:
Next comes the personality test that will determine the personality profile of the new user. Five variables, each representing a Big-Five personality trait, are declared: 
 
After printing some basic instructions (lines 405-412), the program asks the user to evaluate 50 questions giving a rating in the range [1,5], with 1 meaning 'I completely dissagree' and 5 'I completely agree'. First, the question is printed on screen, and then the user input is handles in a loop, so that the user is repeatedly asked for input while the input is not valid:
 
Each question adds or subtracts the given user rating from one of the variables representing each of the personality traits (e for extraversion in the above example). This goes on until all 50 questions are rated by the user. Then using the proccesses explained in the theory section of this study, the final values for the five personality traits are deduced (lines 1086 - 1091):
 
Next, the program prompts the user to wait and enters its final stage.
First, the 'myFiveFactorDatabase' DataFrame is created by reading the file variable 'FiveFactorFile' defined earlier:
 
It contains the values of the Big Five traits expected for each of the genres in the movies database (the mean trait value for each genre). It contains eleven rows (one for each genre) and five columns (one for each trait), excluding the first column which contains the genres names.
After the DataFrame is created, the values deduced for the current user for each trait are subtracted from the values in the respective columns (opennes_final from all rows in the openness column, agreeableness_final from all rows in the agreeableness column and so on), and right after that the absolute value of each trait is taken so that no negative values remain. That way, the closer the user is to a specific trait value, the closer to zero  the result will be:
 
Next, the program sums all the values for each row (each row represents a genre) and makes a new DataFrame, named "genreSum" containing the genre names and that final value for each genre. It's now obvious that the closer to zero the result is, the higher the chances the current user likes the given genre, according to the theory.
  
 
Now the program calls the RatingsNormalized function and stores the result in the "NormalizedTable" DataFrame. Then it calls the knnPersonality5050 and the knnPersonality5050 functions, giving the "RatingsNormalized" and the "genreSum" DataFrames as arguements:
 
 

Finally, the program computes and prints the final results for all three methods:
 
 
 
