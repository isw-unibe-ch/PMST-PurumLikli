# Person Marking in South-Central Trans-Himalayan: Purum Likli

This PARALEX set contains person markers in Purum Likli, including inflected verbal forms and pronouns. It constitutes part of the PMST (Person Marking in South-Central Trans-Himalayan) database.
The PMST database is a collection of person forms from a broad sample of South-Central Trans-Himalayan languages collected with a common methodology and published as PARALEX sets. PMST sets can be used both for describing and analyzing language-internal distributions and for comparison of person forms.

The general design principles of PMST are described in Auderset et al. 2026. Files and columns are described here only where they deviate from the PARALEX standard.
For more details about the data, please consult the data\_sheet.md in the docs folder.

* PMST diverges most from the PARALEX standard and design principles in that the verb forms are abstract and do not contain a lexical verb stem. In its place, we use Σ as a placeholder (as is common in Trans-Himalayan linguistics). This means that the data set cannot be used to study variation in verb stems or inflectional classes.
* The source\_form column in the forms file contains the data exactly as it appears in the source. This may include a lexical verb stem (listed in lexemes). In the orthographic and phonological representation, the lexical verb is replaced by a Σ. This placeholder also appears in the graphemes and sounds files for validation purposes.
* The lexemes file is kept relatively minimal and only lists each lexical stem in orthographic form and its meaning. This is because we do not always have access to forms with stems. For pronouns, "no\_stem" is indicated in the lexeme column in the forms file and verb forms without a stem are labelled "abstract\_entry". These are also listed in the lexemes file (for validation purposes).
* To facilitate comparison across PMST data sets, each file has an additional column with a language identifier. This means that files can be combined from different PMST sets without losing information.
* The morphs file contains a list of all morphs that appear in the data set (apart from the stem) in tokenized IPA. For each morph there is a list of all the forms and cells it appears in.
* The docs folder contains the data sheet with more extensive description of how the data was gathered. 

## Additional information specific to Purum Likli

* Tone: Tone is unmarked, as tonal analysis is pending.
* Mapping between database paradigm labels and Purim Likli descriptive labels based on Singh 2003:
* Database label = Language-specific descriptive label
	* fut.aff = future affirmative
	* fut.neg = future negative
	* nfut.aff = simple (present) aspect
	* nfut.neg = simple (present) negative
*These labels are sometimes translated into Meiteilon (the lingua franca of Manipur) and used during elicitation to specify the consultants of the four tense/polarity forms, see examples given below:
	* 1SG.FA	ei chatkani (I will go)
	* 1SG.FN	ei chatloi (I will not go)
	* 1SG.NFA	ei chatle (I go)
	* 1SG.NFN	ei chatte (I didn't go)
* Transcription: What is transcribed as \[a] may obscure a phonemic vowel length distinction or a distinction between \[a] and \[ə] (schwa). Since the phonology of the language (variety) is still not yet described, for the time being, we only use \[a]. This is subject to further phonological analyses.
* Variation in this data set:
a) Variation between ka- and kin-,and na- and nin-: There are occasional variant forms for the prefixes of 1PLE and 2PL in the affirmative paradigm. According to the language consultant, ka- and na- are probably influence and borrowed from Kom language and varieties, with whom the Purums are in close contact with. That is why these forms are tagged as 'dialect variant'.

e.g: 	1PLE-2PL.FA
	ka-na-mu-sik	(dialect\_var)
	kin-na-mu-sik	(unspecified)

	1PLE-2PL.NFA
	ka-na-mu	(dialect\_var)
	kin-na-mu	(unspecified)

	2PL-1PLE.FA
	na-na-mu-sik	(dialect\_var)
	nin-na-mu-sik	(unspecified)

	2PL-1PLE.NFA
	na-na-mu	(dialect\_var)
	nin-na-mu	(unspecified)



# References

Auderset, Sandra, Hunter L. Brown, Jonathan Reich, Pascal Gerber, Muhammad Zakaria, and Linda Konnerth. 2026. “A Database of Person Marking in South-central Trans-himalayan”. *Journal of Open Humanities Data* 12 (1): 58. https://doi.org/10.5334/johd.505.

Singh, Nameirakpam Gopendro. 2003. A Descriptive Grammar of Purum. PhD thesis. Canchipur: Manipur University