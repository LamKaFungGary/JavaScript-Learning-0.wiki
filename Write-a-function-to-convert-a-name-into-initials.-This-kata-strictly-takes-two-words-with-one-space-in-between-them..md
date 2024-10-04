Welcome to the JavaScript-Learning-0 wiki!

function getFirstLetters(sentence) {
  return sentence
    .split(' ')                          // Split the sentence into words
    .map(word => word.charAt(0))         // Get the first letter of each word
    .join('');                           // Join the letters into a single string
}

const sentence = "Get the first letter of each word";
const result = getFirstLetters(sentence);

console.log(result);

Explanation:
1. split(' '): Splits the sentence into an array of words based on spaces.
2. map(word => word.charAt(0)): For each word, charAt(0) extracts the first character of the word.
3. join(''): Joins the first letters into a single string without spaces.

