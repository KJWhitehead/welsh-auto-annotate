This is a hobby project that started on the 02/09/2026.  The author is a Welsh learner who has only finished Sylfaen level. DO NOT rely on this tool as definitive in any way!

I have not used best practices: my KANBAN is in my head and on paper. 

As of 16:30 on Friday the 4th, I'm realising that this tool on its own, in its current format, might not actually help learning. I think I need to add layers. 
This could mean tools that identify the part of speech or other markers that might help the learner come up with the meaning on their own, or providing Welsh-to-Welsh translations.

As of Wednesday the 9th, I've tried to use the following files for the following things:

mynediad.js: includes the Mynediad vocab from the back of the Dysgu Cymraeg version 2 book; purple text in the chapter starts that isn't at the back of the book; colours, numbers, months, and days; the top 500 words list; prepositions and inflections for 'ar', 'at', 'am', 'wrth', 'i'; and the pronouns; irregular stems of verbs; irregular part tense of gwneud, cael, mynd, dod; irregular verb stems from Welsh Rules and Gramadeg Cymraeg Cyfoes have been added

sylfaen.js: includes the Sylfaen vocab from the back of the Dysgu Cymraeg version 2 book; vocab from the purple boxes and elsewhere that's missing from the book dictionary; vocab from the book Yn Ei Gwsg and various other sources; irregular concise future of gwneud, cael, mynd, dod; conditional of hoffi and gallu; DuoLingo vocab; the dylai/should forms. Note about Duolingo words: a few, such as arogldarth (incense?) and fioddiraddadwy/bioddiraddadwy did not come up on https://geiriadur.uwtsd.ac.uk/ so they were not included. 

canolradd.js: includes the Canolradd vocab from the back of the Dysgu Cymraeg version 2 book and the yn, dros, and o inflected forms; additional inflected forms from Welsh Rules and Gramadeg Cymraeg Cyfoes

bbc.js: includes Geirfa Newyddion from http://news.bbc.co.uk/welsh/hi/newsid_2150000/newsid_2151300/2151336.stm - the original has errors, though.

There's now the option of clicking to add to a study list and the number of clicks will increase the item's priority.

17 Sept: I've made sure that the vocab from Version 2 of Canolradd was uploaded, I've added the h- in "ei hafal" for "her apple"

18 Sept: Massive brainstorm and discovery of free Welsh APIs. I'll have to branch now. Exciting!

19 Sept: Realisation that the API doesn't actually help as it only works for individual words.  Lame. Branches deleted.

28 Sept: Managed to include an API that gives pronunciation! TTS!!!

*End of November update*
Added/Updated:
1. Comparative & superlative irregulars
2. Command forms and concise future endings
3. Uwch vocab
4. Changed the export file from XML to CSV with timestamp

   In progress/Next plans:
1. Adding which chapter the word first appeared. (In progress)
2. Links/Scaffolding to help learners decide what to do next with CSV files: Memrise? Quizlet? Ask AI to generate a text based on the lexis?

