Strange... I think I am noticing a rendering issue with that 'i' in the title so that it looks like an 'l' in the chromium browser on ubuntu. Solution is to use a space before the title

Things to do:
- Chris should do a 10 min tutorial on markdown - focusing on links, heading, images, and bullet list
- Chris should bring the unused cell phone for a hot spot
- Chris write a script in any language and spit out a bunch of key words - spit out key word + new line - python - web user agent
- Mihir will do something similar with news feed and another tool that extracts key words - probably perl


05/06/15
- Chris finished the markdown tutorial
- Mihir got a NYT api - we should use facets for topics
- Chris had trouble install pycurl

05/12/15
- Chris got json to be read in python, working on getting the trend->title out of it
- Useful from Mihir: cat trendExample.txt | python -m json.tool > neat.txt
- Mihir got the top facets from the NYT article

06/16/15
- No meeting 06/18; we will try to meet on Sunday 1PM; Chris will know his schedule by Friday
- Goal for Sunday: Save trending topics into the elastic search
- http://www.ark.cs.cmu.edu/mheilman/questions/
- Eric - look into java code
- Find 3 papers and summarize; first come first serve - see what other people selected first
- Put papers in https://github.com/icwhatuc/auto-quiz-mill/wiki/Research

06/21/15
- Mihir is working on storing everything (google trends, twitter feed, nyt feed + wiki data links) into elastic search
- One can expire documents in elastic search using _tty
- using knowledge graph for making questions https://gate.d5.mpi-inf.mpg.de/q2g/q2G.htm
- Chris, Eric, and Miraj looking into what tools we can use
- Use parser to confirm that a question is a question
- We need to know how they got the popularity information from wikipedia
- Advantage of a knowledge base is that it's gotta be more accurate than just parsing text and generating questions
- We are getting back a lot of facts - only some are valuable; need a way of determine which properties lend themselves to good questions
- Miraj - Popularity metric - how many incoming links to the page
- Gap selection from wikipedia articles?
- We need words to sentence generator... - start with templates
 - given an entity - generate a question/sentence based on common templates
- Chris - look into https://code.google.com/p/simplenlg/ - look into simpleNLG - seems to be useful in combining sentences, but we will need to know the verb
- Eric - templates
- Getting the verb from the wikidata properties may need a manual mapping
- Mihir - finished storing everything in elastic search; expires in a day
- *** NEXT STEP - find a mapping from wikidata properties to verbs for possible natural language generation or use templates

07/21/15
- Had a bit of trouble ssh-ing to Koding, but in the end, just removed existing public keys and added everything anew.
- Mihir wrote sample queries to get data.
- Next time, we are going to make sample templates and plan on where to store those templates.

08/04/15
- Talking about templates
- We can make basic templates for each category, but we need to figure out the most relevant piece of information
-  curl -XPOST https://mpetgxg8c4:8sl7z9gaui@quiz-9057819005.us-east-1.bonsai.io/auto-quiz-mill/entities/_search -d @get_all_entities.json | python -m json.tool > all_entities.json
- working on simple template for people - e.g. He/She was born in ___.
- Chris is working getting a list of all people via perl from the Elastic Search.

08/09/15
- Chris is working getting a list of all people via perl from the Elastic Search.
- We might want to simplify the game to list additional clues after a few seconds and maybe make it into a sprint game of latest trends?
- Miraj working on issue #11
- Mihir working on elastic search refactoring - https://github.com/icwhatuc/auto-quiz-mill/issues/11
- We need to determine the most useful properties
- Finished writing getEntityOfType
- Chris will work on getting record by ID
- Useful properties can be retrieved in common_props.json: citizenship, occupation, sex or gender, date of birth, place of birth, educated at, member of, date of death, employer, member of political party, residence, place of death, member of sports team, spouse, award received, academic degree, handedness, country of origin, participant of, cause of death, student of, field of work, founder 
  
08/11/15
- Make groups of information (least to more specific) and randomly select them
- Writing in js in order to make a webpage better
- Why did the elastic search data wiped out after 1 day? It was set up that way; we are updating it to 4 weeks
- Something happened to the perl script to populate things
- Writing js file to have a proof of concept to print out clues for people
- sprintf-js npm
- need clean up edge cases
- array.length should be moved outside of for loop?

08/13/15
Tasks
- Eric - build react interface to show clues and an answer and style it;
- branch is called hinted-question on github
- modify the react in the jsx folder
- write a page about using babel to compile the js code - look at gs pages as to how Mihir compiles js
- see how to compile sass
- css file should be scss file in the scss folder
- end date - by next Thursday 8/20

- Chris - 
- look up node js and get a hello world app set up (suggest for linux machines)
- write js/perl to store properties/hint phrases/questions into elastic search
- mapping properties -> phrases
- set a webpage to
- set up a user interface to select a property
1. elastic search mapping for properties
2. make a html page to select a property
3. select a property to go to a form page to allow users to modify the sentence/human readable hints
4. submit - hits another url with the data; node js will listen to the data and will push it to elastic search
- end date = by following Thurs 08/27

- Mihir - 
- come up with another way of generating questions
- phrase templates to make it into sentence
- ex: This journalist won the Noble Peace Prize
- also make an interface 
- end date - 08/27/13

08/20/15
- react, react router, reflux: http://blog.krawaller.se/posts/a-reflux-todomvc-codebase-walkthrough/
- react getting started: https://facebook.github.io/react/docs/getting-started.html
