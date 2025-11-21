If you want to install RNA3DB simply run:
```sh
$ git clone https://github.com/marcellszi/rna3db.git && cd rna3db
$ python -m pip install -e .
```
We recommend Python 3.10.* for running RNA3DB.

The following non-Python dependencies are also required to reproduce all steps:
- [MMseqs2](https://github.com/soedinglab/mmseqs2)
- [Infernal](http://eddylab.org/infernal/)

> [!NOTE]
> Installation is only necessary if you wish to [build your own version of RNA3DB](https://github.com/marcellszi/rna3db/wiki/Building-RNA3DB-from-scratc), or [customise the default options](https://github.com/marcellszi/rna3db/wiki/Customising-RNA3DB) (e.g. create your own training/validation/testing splits). It is not necessary to install RNA3DB to begin using the data set. 