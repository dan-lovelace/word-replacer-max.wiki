## Introduction

The regular expression query pattern includes a handful of special tokens to support modification of replacement text's capitalization. The tokens themselves are borrowed from a well-known standard called [Perl-Compatible Regular Expressions](https://www.pcre.org/current/doc/html/pcre2api.html).

## Usage

- `\U` - Sets the case mode to uppercase
- `\L` - Sets the case mode to lowercase
- `\F` - Sets the case mode to titlecase (uppercase first character, then lowercase)
- `\E` - Ends the current case modification

## Examples

A picture is worth a thousand words. Here are all tokens in use[0]:

![Screenshot 2024-10-22 at 9 23 57 PM](https://github.com/user-attachments/assets/390b87a8-7b52-4446-a895-3b95e7edaf19)

[0]: Credit to NASA for their article https://www.nasa.gov/history/history-publications-and-resources/nasa-history-series/50-years-of-solar-system-exploration-historical-perspectives/