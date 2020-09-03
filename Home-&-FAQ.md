# Welcome to JaDe documentation and FAQ.
## What is JaDe ?
JaDe is a tool to detect and classify enjambment in English poetry. The aim is to help researchers in stylistics to gather more evidence to support their claims.

## How do I run it ?
As of now, JaDe is only available as a command line tool and works with python. So you need python installed, ideally python3.7 or higher.
Then, you can run `python run.py [OPT]`.   
JaDe can be run to analyse directories or files, depending on the arguments passed. For instance:   
* `python run.py --dir sylvia_plath,"oscar wilde" --outdir annotated_sylvia_plath,annotated_oscar_wilde`
 
will annotate every file in sylvia_plath & "oscar wilde", as long as they are .txt files, and output two new directories with the annotated files.    

JaDe can handle missing values in `--outdir` arguments. For instance, 
`python run.py --dir sylvia_plath,"oscar wilde" --outdir annotated_sylvia_plath` or `python run.py --dir sylvia_plath,"oscar wilde"` will still work. By default, if no outdir is passed but the `--dir` is used, JaDe will create an `annotated_[dir_name]` directory in your working directory.    
This is also true for the `--file` argument. Note that if you analyse several files at a time, you cannot print them in your terminal windows. 

To run JaDe on a batch of directories or files, make sure to use **commas** to separate your paths, and to wrap your paths around double quotes if there are white-spaces. 

## Can I evaluate it ?
Yes. Run `python run_eval.py [OPT]`. Details on evaluation process can be found [here](https://github.com/MongetE/JaDe#running-evaluation).

If you want to evaluate it with data of your own (in case you have your own corpus annotated with our [typology](ANNOT_DIR = r'JaDe/resources/annotated_poems'
DETECTED_DIR = r'JaDe/resources/detected') and the equivalent corpus annotated with JaDe), change  
`ANNOT_DIR = r'JaDe/resources/annotated_poems'`  
`DETECTED_DIR = r'JaDe/resources/detected'`   
lines 37 and 38 in `run_eval` to the desired paths.