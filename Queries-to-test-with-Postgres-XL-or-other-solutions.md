Basics
Which samples have what (reference, unknown, variant) at chr:start-end interval range

VCF export client (fetchVCF) is ready for benchmarking:
```
fetchVCF --config raboso.cfg --sample 1-00129 1-00129-01 1-00129-02 1-00307 1-00307-01 1-00307-02  --range 1:1-10000000
```