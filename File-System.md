# File System
기존 파일시스템에 Double Indirect, Triple Indirect를 추가한다.

## 0. Design

### 0.1 block
하나의 block은 xv6의 기본 크기인 512 byte로 설정하였다. 그리고 블록을 가리키는 주소를 가지고 있는 block을 만들때 addr의 공간이 4byte 만큼 필요하므로, 다른 블록을 가리키는 블록은 128개의 주소를 가질 수 있다.

### 0.2 Indirect
direct => 12 blocks * 512 bytes
single Indirect => 128 blocks * 512 bytes
double Indirect => 128 * 128 blocks * 512 bytes
triple Indirect => 128 * 128 * 128 blocks * 512 bytes
이론상으로는 총 1032 MB 약 1GB정도의 파일 크기 까지 가질수 있게 되었다.
**(실제 구현상에 차이는 2.2 에서 설명)**

<br>
<hr>
## 1. How to Run

```c
$ cd ./xv6-public/; make clean; make; make CPUS=1 qemu-nox

$ ./hugefiletest
```

## 2 Implement

### 2.1 `inode`
inode의 addres에 double, triple Indirect를 추가하기 위해 기존의 주소 저장공간에 두 자리를 더 확보하였다.
```c
struct inode {
  //...
  uint addrs[NDIRECT + 3]; // direct + single + double + triple
}
```

### 2.2 `FSSIZE`
하나의 파일이 가질수 있는 블록의 최대 사이즈를 40000으로 고정하였다. 이는 40000 * 512 byte로 약 19.5 MB만큼의 파일 최대 크기가 지정되었다.
```c
#define FSSIZE 40000
```

### 2.3 `INDIRECT BLOCK`
0.2 에서 설명한 block의 갯수를 지정하였다.
```c
#define NDINDIRECT NINDIRECT*NINDIRECT
#define NTINDIRECT NDINRECT*NINDIRECT*NINDIRECT
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT + NTINDIRECT)
```

### 2.4 `bmap`, `itrunc`
`bmap` 파일이 필요로 하는 블록의 사이즈가 커질때, 블록이 없으면 블록을 할당해주고, 주소를 잡아준다. 실제 데이터가 있는 곳으로 부터 업데이트를 해주고 주소를 가리키는 곳을 업데이트 해야한다. inode의 13번째 주소에 Double Indirect를, 14번째 주소에 Triple Indirect를 지정하였다.

`itrunc` 파일이 더이상 블록을 사용하지 않을때, bmap에서 할당해주었던 블록들을 free시켜주었다.
![implement](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj4/implement4-1.png)

## 3 Result
huge file (16MB)를 만들고 지우는데, 메모리 leak이 일어나지 않고, 잘 수행되었다.
![result](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123/raw/master/resource/proj4/result4-1.png)
