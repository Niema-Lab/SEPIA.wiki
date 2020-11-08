## **Example Commands**

The following example files are provided to demonstrate how to run SEPIA:
* [`contacts.txt.gz`](example_files/contacts.txt.gz)
* [`optimal_ordering.txt`](example_files/optimal_ordering.txt)
* [`random_ordering.txt`](example_files/random_ordering.txt)
* [`transmissions.txt`](example_files/transmissions.txt)
* [`transmissions_small.txt`](example_files/transmissions_small.txt)

The command below calls `SEPIA.py`, passing in transmission network data (`transmissions.txt`) and contact network data (`contacts.txt.gz`) to generate an optimal ordering based on metric 6 to be evaluated against another algorithm's ordering (`optimal_ordering.txt`) from simulation time starting at 9 and ending at 10. The program will output two values: the Kendall Tau-b correlation coefficient between the two orderings and the accompanying p-value.
```
python3 SEPIA.py -m 6 -i optimal_ordering.txt -t transmissions.txt -c contacts.txt.gz -s 9 -e 10        	
```

The command below calls `make_violinplots.py` to generate violin plots comparing the correlation of orderings made by prioritization methods ProACT and HIV-TRACE with the optimal ordering generated using metric 1 on a collection of simulation datasets.
```
python3 make_violinplots.py 1
```