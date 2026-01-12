
### 0. prechange
```
# kernel=$(source /etc/os-release; echo $ID | tr A-Z a-z)
kernel=$(. /etc/os-release; echo $ID | tr A-Z a-z)
```
openGauss-third_party/build/get_PlatForm_str.sh
### 1. error while loading shared libraries: libssl.so.1.1
#### issue
--------------------------------python3-------------------------------------------------
./Modules/signalmodule.c: In function ‘signal_siginterrupt_impl’:
./Modules/signalmodule.c:524:5: warning: ‘siginterrupt’ is deprecated: Use sigaction with SA_RESTART instead [-Wdeprecated-declarations]
  524 |     if (siginterrupt(signalnum, flag)<0) {
      |     ^~
In file included from ./Modules/signalmodule.c:22:
/usr/include/signal.h:324:12: note: declared here
  324 | extern int siginterrupt (int __sig, int __interrupt) __THROW
      |            ^~~~~~~~~~~~
./python: error while loading shared libraries: libssl.so.1.1: cannot open shared object file: No such file or directory
make: *** [Makefile:607: pybuilddir.txt] Error 1
#### solution
export LD_LIBRARY_PATH=/home/embed2/code/projects/opengauss/openGauss-third_party/output/kernel/dependency/openssl/comm/lib:$LD_LIBRARY_PATH
### 2. Syntax error: license_control/build.sh
#### issue
---------------------------license_control---------------------------------------------
[license_control] 0.00
build.sh: 53: Syntax error: "(" unexpected
#### solution
sh build.sh -> bash build.sh
### 3. cannot stat 'lib64'
#### issue
------------------------------cJSON------------------------------------------------------
mv: cannot stat 'lib64': No such file or directory
#### solution
```
# mv lib64 lib # 注释
```
openGauss-third_party/dependency/cJSON/build_component.sh/line63
### 4. mv same file: cryptography
#### issue
-------------------------------cryptography----------------------------------------------
mv: '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/cryptography/../../output/install_tools//cryptography/hazmat/bindings/_openssl.abi3.so' and '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/cryptography/../../output/install_tools//cryptography/hazmat/bindings/_openssl.abi3.so' are the same file
mv: '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/cryptography/../../output/install_tools//cryptography/hazmat/bindings/_padding.abi3.so' and '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/cryptography/../../output/install_tools//cryptography/hazmat/bindings/_padding.abi3.so' are the same file
#### solution
```
if [[ -d "$TARGET_PATH/cryptography/hazmat/bindings" ]]; then
    mkdir -p $TARGET_PATH/cryptography/hazmat/bindings/$lib_dir
    cp build/lib*/cryptography/hazmat/bindings/*.so $TARGET_PATH/cryptography/hazmat/bindings/$lib_dir
else
    cp -r build/lib*/* $TARGET_PATH
    # mkdir -p $TARGET_PATH/cryptography/hazmat/bindings/$lib_dir # 注释
    # mv $TARGET_PATH/cryptography/hazmat/bindings/*.so $TARGET_PATH/cryptography/hazmat/bindings/$lib_dir # 注释
fi
```
openGauss-third_party/dependency/cryptography/build.sh/line37
### 5. mv same file: bcrypt
#### issue
mv: '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/bcrypt/../../output/install_tools/bcrypt/_bcrypt.abi3.so' and '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/bcrypt/../../output/install_tools/bcrypt/_bcrypt.abi3.so' are the same file
#### solution
```
python3 setup.py install --user
if [[ -d "$TARGET_PATH/bcrypt" ]]; then
    mkdir -p $TARGET_PATH/bcrypt/$lib_dir
    cp build/lib*/bcrypt/_bcrypt.abi3.so $TARGET_PATH/bcrypt/$lib_dir
else
    cp -r build/lib*/* $TARGET_PATH
    mkdir -p $TARGET_PATH/bcrypt/$lib_dir
    # mv $TARGET_PATH/bcrypt/_bcrypt.abi3.so $TARGET_PATH/bcrypt/$lib_dir # 注释
fi
```
openGauss-third_party/dependency/bcrypt/build.sh
### 6. mv same file: pynacl
#### issue
mv: '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/pynacl/../../output/install_tools//nacl/_sodium.abi3.so' and '/home/embed2/code/projects/opengauss/openGauss-third_party/dependency/pynacl/../../output/install_tools//nacl/_sodium.abi3.so' are the same file
#### solution
```
python3 setup.py install --user
if [[ -d "$TARGET_PATH/nacl" ]]; then
    mkdir -p $TARGET_PATH/nacl/$lib_dir
    cp build/lib*/nacl/_sodium.abi3.so $TARGET_PATH/nacl/$lib_dir
else
    cp -r build/lib*/* $TARGET_PATH
    mkdir -p $TARGET_PATH/nacl/$lib_dir
    # mv $TARGET_PATH/nacl/_sodium.abi3.so $TARGET_PATH/nacl/$lib_dir # 注释
fi
```
### 7. mv: cannot stat
#### issue
-----------------------------------------zstd--------------------------------------------
mv: cannot stat '../../../../install_comm/lib64/libzstd*': No such file or directory
#### solution
```
# mv  ../../../../install_comm/lib64/libzstd* ../../../../install_comm/lib/ # 注释
```
### 8. mv: cannot stat
#### issue
---------------------------------------nghttp2------------------------------------------
In file included from /usr/include/openssl/x509.h:33,
                 from /usr/include/openssl/ssl.h:31,
                 from /home/embed2/code/projects/opengauss/openGauss-third_party/dependency/nghttp2/nghttp2/examples/libevent-server.c:65:
/usr/include/openssl/ec.h:1003:28: note: declared here
 1003 | OSSL_DEPRECATEDIN_3_0 void EC_KEY_free(EC_KEY *key);
      |                            ^~~~~~~~~~~
mv: cannot stat 'install_comm/lib64': No such file or directory
#### solution
```
# mv install_comm/lib64 install_comm/lib # 注释
```
