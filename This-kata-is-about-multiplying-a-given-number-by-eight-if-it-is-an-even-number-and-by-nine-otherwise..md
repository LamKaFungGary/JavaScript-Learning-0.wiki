function multiplyByEightOrNine(num) {
  if (num % 2 === 0) {
    return num * 8;  // If the number is even, multiply by 8
  } else {
    return num * 9;  // If the number is odd, multiply by 9
  }
}

// Example usage
console.log(multiplyByEightOrNine(4));  // Outputs: 32 (4 * 8)
console.log(multiplyByEightOrNine(5));  // Outputs: 45 (5 * 9)

Explanation:
The num % 2 === 0 checks if the number is even. If true, the number is multiplied by 8.
If the number is odd (num % 2 !== 0), it will be multiplied by 9.
Simplified Version (Ternary Operator):
If you want a more compact version, you can use the ternary operator:

function multiplyByEightOrNine(num) {
  return num % 2 === 0 ? num * 8 : num * 9;
}

// Example usage
console.log(multiplyByEightOrNine(4));  // Outputs: 32
console.log(multiplyByEightOrNine(5));  // Outputs: 45

Other: 
function simpleMultiplication(n) {
    return n * (n % 2 ? 9 : 8);
}

