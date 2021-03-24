Thank you for your interest in translating this site!
If you'd like to translate it, the files which need translating can be found here:
https://github.com/sixtriangles/sixtriangles.github.io

I use ?? in this explanation for a 2-letter language code, this should be replaced with the typical language code for your language

Specifically, these files (csv files can be edited in a spreadsheet editor such as excel or google sheets)
Triangles.csv - Needs 4 new columns, ??, ??0, ??1, and ??2, and translate the word in each column with the word

languages.csv - Needs 1 new column, ??, and translate each line. The $ is replaced by the words in ??0, ??1, and ??2 from the previous file. Unfortunately, I don't have a good way to allow these to change based on word gender, if your langugage has those. If it can be followed by multiple gendered words and has a different form, you could try something like "a(n)" as a sort of English example. Perhaps not quite as clean as the English version, but I think that would be easiest.

questions.csv - the biggest file probably, needs a ?? column with all the sentences translated

index.html - you can edit this in a text editor, everything from like line 31-77 probably should be translated so people know what their scores mean. Don't touch the html stuff inside the <>. (you'll see lots of 'p' and 'h3' and 'strong', those don't need any sort of translating)