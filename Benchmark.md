# Benchmark

## Result
Conducted benchmark using the same benchmark files for JavaScript's clvm_tools and Python's clvm_tools.

1. clvm_tools(js)-clvm(js)
2. clvm_tools(js)-clvm(rust)
3. clvm_tools(python)-clvm(python)
4. clvm_tools(python)-clvm(rust)

![](https://user-images.githubusercontent.com/84098616/130278346-fc47f3d3-7c3b-4f09-ba3d-e94ea0c9f774.png)
![](https://user-images.githubusercontent.com/84098616/130278393-f9a70786-868a-487d-a614-a8924254779c.png)
![](https://user-images.githubusercontent.com/84098616/130278410-f20ecacc-5719-41f8-92ad-77b10136cb72.png)
![](https://user-images.githubusercontent.com/84098616/130278416-d942ea8e-1f44-4606-a90b-dc0be93e6ba9.png)

---------------------------------------

## Setup
```shell
git clone https://github.com/Chia-Mine/clvm_tools-js
cd clvm_tools-js
yarn # or npm install
yarn build # or npm run build
```

## Generate benchmark files
```shell
yarn gen-bench -p common
```
Generated benchmark files can be used by original Python's clvm_tools.

## Run benchmark
### clvm_tools(js)-clvm(js)
```shell
yarn run-bench -f -n 3 -g "all_args-4-200.clvm|all_nest-4-200.clvm|any_args-4-200.clvm|any_nest-4-200.clvm|apply-200.clvm|ash_nest-4-200.clvm|concat-4-200.clvm|concat_args-4-200.clvm|cons_nest-4-200.clvm|div-4-200.clvm|divmod-4-200.clvm|eq-4-200.clvm|first-4-200.clvm|first_empty-4-200.clvm|gr-4-200.clvm|grs-4-200.clvm|if-4-200.clvm|listp-4-200.clvm|logand-4-200.clvm|logand_args-4-200.clvm|logand_empty-4-200.clvm|logior-4-200.clvm|logior_args-4-200.clvm|logior_empty-4-200.clvm|lognot_nest-4-200.clvm|logxor-4-200.clvm|logxor_args-4-200.clvm|logxor_empty-4-200.clvm|lookup-2-200.clvm|lookup_2-2-200.clvm|lsh_nest-4-200.clvm|minus-4-200.clvm|minus_args-4-200.clvm|minus_empty-4-200.clvm|mul-4-200.clvm|mul_empty-4-200.clvm|mul_nest1-4-200.clvm|not_nest-4-200.clvm|plus-4-200.clvm|plus_args-4-200.clvm|plus_empty-4-200.clvm|point_add_args-48-200.clvm|point_add_nest-48-200.clvm|pubkey-4-200.clvm|rest-4-200.clvm|sha-4-200.clvm|sha_args-4-200.clvm|sha_empty-4-200.clvm|strlen-4-200.clvm"
```
### clvm_tools(js)-clvm(rust)
```shell
yarn run-bench -b rust -f -n 3 -g "all_args-4-200.clvm|all_nest-4-200.clvm|any_args-4-200.clvm|any_nest-4-200.clvm|apply-200.clvm|ash_nest-4-200.clvm|concat-4-200.clvm|concat_args-4-200.clvm|cons_nest-4-200.clvm|div-4-200.clvm|divmod-4-200.clvm|eq-4-200.clvm|first-4-200.clvm|first_empty-4-200.clvm|gr-4-200.clvm|grs-4-200.clvm|if-4-200.clvm|listp-4-200.clvm|logand-4-200.clvm|logand_args-4-200.clvm|logand_empty-4-200.clvm|logior-4-200.clvm|logior_args-4-200.clvm|logior_empty-4-200.clvm|lognot_nest-4-200.clvm|logxor-4-200.clvm|logxor_args-4-200.clvm|logxor_empty-4-200.clvm|lookup-2-200.clvm|lookup_2-2-200.clvm|lsh_nest-4-200.clvm|minus-4-200.clvm|minus_args-4-200.clvm|minus_empty-4-200.clvm|mul-4-200.clvm|mul_empty-4-200.clvm|mul_nest1-4-200.clvm|not_nest-4-200.clvm|plus-4-200.clvm|plus_args-4-200.clvm|plus_empty-4-200.clvm|point_add_args-48-200.clvm|point_add_nest-48-200.clvm|pubkey-4-200.clvm|rest-4-200.clvm|sha-4-200.clvm|sha_args-4-200.clvm|sha_empty-4-200.clvm|strlen-4-200.clvm"
```
