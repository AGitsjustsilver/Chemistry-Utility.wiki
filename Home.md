Welcome to the Chemistry-Utility wiki!

#Classes


##Elements
###Variables 
String[ ] elementName - private - array that contains the names of elements

String[ ] elementSymbol - private - array that contains the symbols of elements

Integer[ ] atomicNumber - private - array that contains the atomic number of elements

Double[ ] atomicMass - private - array that contains the atomic masses of elements

Integer find - private - and integer that holds the position of the element in the arrays

###Constructors
Elements( ) - default constructor setting find to 0

Elements( int number ) - Constructor that takes in an integer number and set the find to the elements position in the arrays.

Elements( String name ) - Constructor that takes in the name of the element and checks it through the arrays that use strings and set the position.

###Methods
Double getMolarMass( Compound comp ) - takes in a compound and finds the total molar mass of the compound. breaks down the compound into individual elements, takes their atomic masses, and multiplies them by the amount of the elements that are also found.

Double getMolarMass( String atom1, int numOfAtom1 ) - takes in the atom name and the amount of that atom and finds the total mass of that singular molecule. 

String toString( ) - returns the information of an element.

Integer getFind( ) - returns the find variable.

String getElementName( int find ) - returns the element's name using the find variable.

String getElementSymbol( int find ) - returns the element's symbol using the find variable.

Integer getAtomicNumber( int find ) - returns the element's atomic number using the find variable.

Double getAtomicMass( int find ) - returns the element's atomic mass using the find variable.


##Compound

###Variables
Elements in - private - placeholder variable

String compound - private - takes in the compound name and is used to get broken down.

###Constructors
Compound( ) - constructor that sets the compound variable to null.

Compound( String comp ) - constructor that sets the compound variable to the compound imputed.

###Methods
String getCompound() - returns the compound variable

String[] getInd() - returns the individual elements with how many it has in an array.

ArrayList<String> getElements() - returns an arraylist of the element's symbols by themselves.

ArrayList<Integer> getNumbers() - returns an arraylist of the number of elements by themselves.

String toString() - gets the names of the individual elements, their individual masses, and the total mass of the compound.