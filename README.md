# Group Anagrams - Java

## Problem Statement

Given an array of strings, group the anagrams together.

Anagrams are words that contain the same characters with the
same frequency.

## Example

Input:

["eat", "tea", "tan", "ate", "nat", "bat"]

Output:

[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]

## Explanation

The words "eat", "tea", and "ate" contain the same characters.

The words "tan" and "nat" also contain the same characters.

Therefore, they are grouped together.

## Approach

1. Take each string.
2. Convert it into a character array.
3. Sort the characters.
4. Use the sorted string as a key in a HashMap.
5. Add the original string to its corresponding group.

For example:

eat → aet
tea → aet
ate → aet

All three have the same key, so they are placed in the same group.

## Complexity

- Time Complexity: O(n × k log k)
- Space Complexity: O(n × k)

Where:
- `n` = number of strings
- `k` = maximum length of a string

## Language

Java

## Data Structure

HashMap

## Author

M. Pallavi
