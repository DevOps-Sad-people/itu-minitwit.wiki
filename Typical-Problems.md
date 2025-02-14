# Typical problems

## Migration

### Migration python checks
In Python simply asking whether a specific key is within an object, it will not accept an empty string.

Python code:
<img width="656" alt="image" src="https://github.com/user-attachments/assets/4a65dddd-0039-4def-9b95-9b4f040f89c4" />

In Ruby however, we also need to check whether the string is empty. To ensure that we adhere to the specification of the provided application, this also needs to be added.
Ruby code:
<img width="779" alt="image" src="https://github.com/user-attachments/assets/2b385bef-66a4-4e07-a2a7-4eb85f325203" />
