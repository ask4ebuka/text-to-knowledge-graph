# From a sentence to a small knowledge graph

A short Python pipeline that reads a sentence of English and turns it into linked data. I wrote it in spring 2017 as part of my university dissertation.

Give it a sentence such as:

> Police have arrested 1,000 people suspected of being part of a movement blamed for the failed 2016 coup.

and it writes an RDF file saying, in effect, *Police – arrest – person*, with each of the three parts pointing at its page in DBpedia (the structured version of Wikipedia).

The technique is open information extraction followed by entity linking.

## How it works

| Step | File | What happens |
|---|---|---|
| 1. Find the facts | `soie.py` | Splits the text into sentences and asks Stanford CoreNLP's OpenIE annotator for a relation, a subject and an object |
| 2. Tidy the words | `testDBpeadia.py` | Reduces each part to its base form: "have arrested" becomes "arrest", "1,000 people" becomes "person" |
| 3. Link to DBpedia | `testDBpeadia.py` | Looks each part up with DBpedia Spotlight and keeps the address of the best match |
| 4. Build the graph | `InsertRDF.py` | Adds the three addresses to an RDF graph with `rdflib`, using a blank node where no match was found, and writes `output.rdf` |

`main.py` runs the four steps in order. `output.rdf` in this repository is the result for the sentence above.

## Running it

It needs Python 3 with `nltk`, `pycorenlp`, `pyspotlight`, `inflect` and `rdflib`, and a Stanford CoreNLP server running on the same computer at port 9000.

1. Start the CoreNLP server.
2. Put your text in the `Text` line near the top of `main.py`.
3. Run `python main.py`.
4. Open `output.rdf`.

## What is unfinished

- **Sentiment.** `SA.py` scores a sentence with TextBlob. It is not connected to the pipeline.
- **A web page.** `flask_web.py` and `UI.html` are the start of a form for pasting text in. They do not work yet.
- **One fact per sentence.** Only the first relation found in each sentence is kept.

## Status

This is kept as a record of the work and is not maintained. It has not been run since 2017. The DBpedia Spotlight address in the code is the one in use then and may have changed.
