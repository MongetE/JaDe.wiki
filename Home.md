Welcome to JaDe documentation.
## What is JaDe ?
JaDe is a tool to detect and classify enjambment in English poetry. The aim is to help researchers in stylistics to gather more evidence to support their claims.

## Contents
- [FAQ](https://github.com/MongetE/JaDe/wiki/Home/_edit#faq)
- [Running JaDe](https://github.com/MongetE/JaDe/wiki/Running-JaDe)
- [Evaluation](https://github.com/MongetE/JaDe/wiki/Evaluation)

## FAQ
### How do I run it ?
As of now, JaDe is only available as a command line tool and works with python. So you need python installed, ideally python3.7 or higher. Once dependencies are installed with `pip install -r requirements.txt`, you can run `python run.py [OPT]`. See [Running JaDe](https://github.com/MongetE/JaDe/wiki/Running-JaDe)


### Can I evaluate it ?
Yes. Run `python run_eval.py [OPT]`. Details on evaluation process can be found [here](https://github.com/MongetE/JaDe#running-evaluation) and [there](https://github.com/MongetE/JaDe/wiki/Evaluation).

### What do the annotations mean ?
To detect enjambment, we use a typology that relies heavily on syntactic cues. Thus, we distinguish mainly between enjambment occuring within the same clause (*pb_*, short for *phrase_bounded*), between clauses occupying diffrent grammatical functions (*ex*, short for *expansions*). You can find the whole list of annotations and their meaning [here](https://zenodo.org/record/3992703)