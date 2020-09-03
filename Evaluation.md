JaDe comes with an evaluation module, `evaluation.py`. This module can be used to reproduce the results presented in the [Readme](https://github.com/MongetE/JaDe#results), or evaluate each classifier separately. JaDe works with three classifiers, and the results provided in the Readme correspond to the combination of all three of them. 

## Reproducing the results

Reproducing the results presented in the Readme is pretty straightforward once the project is set up: run `python evaluation.py`. 

## Playing around

### Evaluating classifiers

You can evaluate each module separetely by running `python evaluation.py --classifier [dependencies|regex|dictionary|all] --anotate True`. 
The `--annotate`argument is particularly important to evaluate the specified classifier and only the specified classifier. 

### Output confusion matrix
You can also use `evaluation.py` to build a confusion matrix. To do so, simply pass `--confusion True` along with the rest of your arguments.

### Changing language model

By default, JaDe and its evaluation module use spaCy smallest model, `en_core_web_sm`. By passing the `--model` argument, you can evaluate JaDe with the model of your choice, and *should* work with your own spaCy model (this hasn't been tested).
Please note that spacy English models use [UD POS tagset](https://universaldependencies.org/u/pos/index.html) and the [OntoNote 5](https://catalog.ldc.upenn.edu/LDC2013T19) version of the [PennTree Bank tagset](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) ([see also](https://spacy.io/api/annotation#pos-tagging)) and the [clearNLP dependency scheme](https://github.com/clir/clearnlp-guidelines/blob/master/md/specifications/dependency_labels.md) [(see also)](https://spacy.io/api/annotation#dependency-parsing). If your spaCy model doesn't, there's a good chance that JaDe will perform poorly. 

### Evaluate using your own corpus

If you want to evaluate it with data of your own (in case you have your own corpus annotated with our [guidelines and typology](https://zenodo.org/record/3992703) and the equivalent corpus annotated with JaDe), change  
`ANNOT_DIR = r'JaDe/resources/annotated_poems'`  
`DETECTED_DIR = r'JaDe/resources/detected'`   
lines 37 and 38 in `evaluation` to the desired paths.