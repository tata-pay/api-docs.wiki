##### The general steps for generating a signature are as follows:

- Step 1: Consider all the data sent or received as a set M. Sort the non-empty parameter values in set M according to their ASCII code in ascending order (lexicographically), and concatenate them into a string called stringA using URL key-value pair format (i.e., key1=value1&key2=value2…).
```
  Please note the following important rules:
  ◆ Remove spaces on both sides of parameters;
  ◆ Sort parameter names in lexicographic order of ASCII codes;
  ◆ Do not include empty parameter values when signing;
  ◆ Distinguish between uppercase and lowercase letters in parameter names;
  ◆ When verifying signatures, do not include the sign parameter transmitted during API calls or active notifications. Instead, verify the generated signature against this sign value.
  ◆ Additional fields may be added to interfaces. Therefore, support for additional extended fields must be provided when verifying signatures.
```
- Step 2: Append key to stringA (i.e., stringA&key=value) to obtain a new string called stringSignTemp. Then perform an MD5 operation on this new string and convert all characters of the resulting hash value to lowercase letters. This will give you your final signature value called signValue.