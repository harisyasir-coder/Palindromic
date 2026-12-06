# Palindromic
this is C++ program to print next palindromic number

#include <bits/stdc++.h>
using namespace std;
int main() {
    int a{};
    string result, temp;
    cout << "Enter a number: ";
    cin >> a;
    do {
        a++;
        result = to_string(a);
        temp = result;
        reverse(temp.begin(), temp.end());
      } while (result != temp);
      cout << "Next palindrome number is: " << a;
}
