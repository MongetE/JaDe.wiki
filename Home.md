# Welcome to JaDe documentation and FAQ.
## What is JaDe ?
JaDe is a tool to detect and classify enjambment in English poetry. The aim is to help researchers in stylistics to gather more evidence to support their claims.

## How do I run it ?
As of now, JaDe is only available as a command line tool and works with python. So you need python installed, ideally python3.7 or higher. Once dependencies are installed with `pip install -r requirements.txt`, you can run `python run.py [OPT]`.   

### Basic analysis
You can run JaDe on a single file or directory, depending on the argument passed. If `--file` is passed, `--save` can be set to False and the analysis will be shown in the terminal window. Otherwise, `--save` is set to True, so that analysis is saved to disk. `--dir`and `--file` are exclusive.

- [✓] `python run.py --dir sylvia_plath --outdir annotated_sylvia_plath --model en_core_web_lg` 
- [✓] `python run.py --file sylvia_plath/Admonition.txt --outfile annotated_Admonition.txt` 
- [☓] `python run.py --dir oscar_wilde --outdir oscar_wilde --file sylvia_plath\Admonition.txt`

### Batch analysis
JaDe can be run to analyse directories or files, depending on the arguments passed. For instance:  
`python run.py --dir sylvia_plath --dir "oscar wilde" --outdir annotated_sylvia_plath --outdir annotated_oscar_wilde` will analyse files in both --dir directories and save them in corresponding --outdir directories. To analyse a batch of files, simple replace `--dir` by `--file`. 

will 
Make sure to align your input and output directories to avoid mix-up. 
- [✓] `python run.py --dir sylvia_plath --dir oscar_wilde --outdir annotated_sylvia_plath --outdir annotated_sylvia_plath`
- [✓] `python run.py --dir sylvia_plath --outdir annotated_sylvia_plath --dir oscar_wilde --outdir annotated_oscar_wilde` 
- [☓] `python run.py --dir sylvia_plath --dir oscar_wilde --outdir oscar_wilde --outdir sylvia_plath`
 
will annotate every file in sylvia_plath & "oscar wilde", as long as they are .txt files, and output two new directories with the annotated files.    

JaDe can handle missing values in `--outdir` arguments. For instance, 
`python run.py --dir sylvia_plath,"oscar wilde" --outdir annotated_sylvia_plath` or `python run.py --dir sylvia_plath,"oscar wilde"` will still work. By default, if no outdir is passed but the `--dir` is used, JaDe will create an `annotated_[dir_name]` directory in your working directory.    
This is also true for the `--file` argument. Note that if you analyse several files at a time, you cannot print them in your terminal windows. 



## Can I evaluate it ?
Yes. Run `python run_eval.py [OPT]`. Details on evaluation process can be found [here](https://github.com/MongetE/JaDe#running-evaluation).

If you want to evaluate it with data of your own (in case you have your own corpus annotated with our [typology](ANNOT_DIR = r'JaDe/resources/annotated_poems'
DETECTED_DIR = r'JaDe/resources/detected') and the equivalent corpus annotated with JaDe), change  
`ANNOT_DIR = r'JaDe/resources/annotated_poems'`  
`DETECTED_DIR = r'JaDe/resources/detected'`   
lines 37 and 38 in `run_eval` to the desired paths.