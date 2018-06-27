# Graph Based Unsupervised Word Sense Disambiguation

Word Sense Disambiguation system needed steps to start.

_1- Downloading Wikipedia dump file from [dumps.wikimedia.org](https://dumps.wikimedia.org/)._
Find the *-meta-current.xml.bz2 file link.
For example 
* English dump file link is [https://dumps.wikimedia.org/enwiki/20180320/enwiki-20180320-pages-meta-current.xml.bz2](https://dumps.wikimedia.org/enwiki/20180320/enwiki-20180320-pages-meta-current.xml.bz2) 
* Persian dump file link is [https://dumps.wikimedia.org/fawiki/20180320/fawiki-20180320-pages-meta-current.xml.bz2](https://dumps.wikimedia.org/fawiki/20180320/fawiki-20180320-pages-meta-current.xml.bz2)

_2- Extracting wiki documents from dump file._
`corpus.wikipedia.steps.StepOneExtractRawPages`

_3- Removing useless tags and character from cleaned dump file._
`corpus.wikipedia.steps.StepTwoClearText `

_4- Extracting cleaned dump sentences._
`corpus.wikipedia.spark.SparkExtractParagraphsFromClearedWikiText`

_5- POS tagging sentences._
`nlp.mapred.MapredExtractPosTaggedSentence`
`nlp.spark.SparkExtractPosTaggedSentence`

_6- Extracting and Storing tokens co-occurrence in database._

_7- Starting unsupervised graph based WSD system based on co-occurrence database._

