The function takes a name as its only argument, and returns one of the following strings:

name + " plays banjo" 
name + " does not play banjo"
Names given are always valid strings.


---------------------------------------------------------------------------------------------------------------------------------------------------------

Method 1: Using startsWith()
The startsWith() method checks if a string starts with a specific character or substring. Since JavaScript is case-sensitive, you'll need to check for both uppercase R and lowercase r.

function startsWithR(name) {
  return name.startsWith('R') || name.startsWith('r');
}

console.log(startsWithR("Rick")); // true
console.log(startsWithR("robert")); // true
console.log(startsWithR("John")); // false
Method 2: Using Regular Expressions
You can also use a regular expression to check if the string starts with either R or r.

function startsWithR(name) {
  return /^[Rr]/.test(name);
}

console.log(startsWithR("Rick")); // true
console.log(startsWithR("robert")); // true
console.log(startsWithR("John")); // false


Explanation of Regular Expression:
^[Rr]:
^ ensures the match occurs at the start of the string.
[Rr] is a character class that matches either uppercase R or lowercase r.
.test(name):
The .test() method checks if the regular expression matches the beginning of the string.
Both methods are effective for checking if a string starts with the letter "R" or "r."


Other:
function areYouPlayingBanjo(name) {
  return name + (name[0].toLowerCase() == 'r' ? ' plays' : ' does not play') + " banjo";
}