JaDe can be used for single (aka basic) or multiple analysis (aka batch). 

## Basic analysis
You can run JaDe on a single file or directory, depending on the argument passed. If `--file` is passed, `--save` can be set to False and the analysis will be shown in the terminal window. Otherwise, `--save` is set to True, so that analysis is saved to disk. `--dir`and `--file` are exclusive.

- [✓] `python run.py --dir sylvia_plath --outdir annotated_sylvia_plath --model en_core_web_lg` 
- [✓] `python run.py --file sylvia_plath/Admonition.txt --outfile annotated_Admonition.txt` 
- [☓] `python run.py --dir oscar_wilde --outdir oscar_wilde --file sylvia_plath\Admonition.txt`

## Batch analysis
JaDe can be run to analyse directories or files, depending on the arguments passed. For instance:  
`python run.py --dir sylvia_plath --dir "oscar wilde" --outdir annotated_sylvia_plath --outdir annotated_oscar_wilde` will analyse files in both --dir directories and save them in corresponding --outdir directories. To analyse a batch of files, simply replace `--dir` by `--file`. 

Make sure to align your input and output directories to avoid mix-up. 
- [✓] `python run.py --dir sylvia_plath --dir oscar_wilde --outdir annotated_sylvia_plath --outdir annotated_oscar_wilde`
- [✓] `python run.py --dir sylvia_plath --outdir annotated_sylvia_plath --dir oscar_wilde --outdir annotated_oscar_wilde` 
- [☓] `python run.py --dir sylvia_plath --dir oscar_wilde --outdir oscar_wilde --outdir sylvia_plath`

## Missing arguments? 
JaDe can handle missing values in `--outdir` arguments. For instance, 
`python run.py --dir sylvia_plath --dir "oscar wilde" --outdir annotated_sylvia_plath` or `python run.py --dir sylvia_plath --dir "oscar wilde"` will still work. By default, if no outdir is passed but the `--dir` is used, JaDe will create an `annotated_[dir_name]` directory in your working directory.    
This is also true for the `--file` argument. Note that if you analyse several files at a time, you cannot print them in your terminal windows. 