# File System
## MileStone 1: Expand the maximum size of a file

원래 xv6에서는 파일을 저장할 때 1 level indirect inode만 지원한다.

그렇기 때문에 파일의 최대 크기는 NDIRECT (12) * BSIZE(512bytes) + (BSIZE / 4bytes) * BSIZE(512bytes) = 71680bytes였다.

그렇기에 inode가 가질 수 있는 indirect level을 3-level까지 늘려서 파일의 최대 크기를 늘리고자 한다.

이를 위해 기존 inode에서 direct block의 개수를 2개 줄이고, 마지막 entry 2개를 각각 2-level, 3-level indirect block entry로 사용하도록 했다.

<br>

### File Size
이런 방식으로 구현했을 때 최대 file 크기는 
- direct blocks: NDIRECT(10) * BSIZE(512bytes) = 10 Blocks =  5120bytes = 5KBytes
- 1-level indirect blocks: (BSIZE / 4bytes) * BSIZE  = 128 Blocks = 64KBytes
- 2-level indirect blokcs: (BSIZE / 4bytes) * (BSIZE / 4bytes) * BSIZE(512bytes) =  16384 blocks = 8MBytes
- 3-level indirect blocks: (BSIZE / 4bytes) * (BSIZE / 4bytes) * (BSIZE / 4bytes) * BSIZE = 268435456 blocks =  1GBytes
- total size = 1GB + 8MB + 69KB

<br>

### Constant Modification
#### NDIRECT, MAXFILE in fs.h
	    .
	    .
	    .
    #define  NDIRECT  10
    
    #define  NINDIRECT (BSIZE / sizeof(uint))
    
    #define  MAXFILE (NDIRECT + NINDIRECT + NINDIRECT * NINDIRECT + NINDIRECT * NINDIRECT * NINDIRECT)
	    .
	    .
	    .

inode에서 direct하게 block을 가리키는 entry 수를 의미하는 `NDIRECT`를 12->10으로 바꿨다. 이는 direct entry 2개를 (`NDIRECT + 1`, `NDIRECT + 2`) 2-level, 3-level entry로 쓰기 위함이다.

또한, file이 가질 수 있는 최대 block 수를 나타내는 `MAXFILE` 값을 "File Size" 에서 설명했던 대로 수정했다.

<br>

#### FSSIZE in param.h

    #define  FSSIZE  40000  // size of file system in blocks

명세에 나온 것처럼 file system이 가질 수 있는 최대 block의 개수인 `FSSIZE`의 값을 40000으로 바꿨다.

<br>

### Struct Modification

#### struct dinode in fs.h

    // On-disk inode structure
    
    struct  dinode {
    
		    .
		    .
		    .
	    
	    uint addrs[NDIRECT+3]; // Data block addresses
	    
    };

on-disk inode를 나타내는 `dinode` 구조체를 NDIRECT의 변화에 맞춰 entry 수를 동일하게 유지할 수 있도록 변경했다.

<br>

#### struct inode in file.h

    // in-memory copy of an inode
    
    struct  inode {
    
		    .
		    .
		    .
		    
	    uint addrs[NDIRECT+3];
    
    };

마찬가지로 in-memory inode를 나타내는 `inode` 구조체 또한 변경했다.

<br>

### Function Modification

#### bmap in fs.c

    // Return the disk block address of the nth block in inode ip.
    
    // If there is no such block, bmap allocates one.
    
    static  uint
    
    bmap(struct inode *ip, uint bn)
    
    {
    
	    uint addr, *a;
	    
	    struct buf *bp;
	    
	    int index1, index2, index3;
	    
	      
	    
	    if(bn < NDIRECT){
	    
		    if((addr = ip->addrs[bn]) ==  0)
	    
			    ip->addrs[bn] = addr =  balloc(ip->dev);
	    
		    return addr;
	    
	    }
	    
	    bn -= NDIRECT;
	    
	      
	    
	    if(bn < NINDIRECT){
	    
		    // Load indirect block, allocating if necessary.
		    
		    if((addr = ip->addrs[NDIRECT]) ==  0)
		    
			    ip->addrs[NDIRECT] = addr =  balloc(ip->dev);
		    
		    bp =  bread(ip->dev, addr);
		    
		    a = (uint*)bp->data;
		    
		    if((addr = a[bn]) ==  0){
		    
			    a[bn] = addr =  balloc(ip->dev);
		    
			    log_write(bp);
	    
		    }
	    
		    brelse(bp);
	    
		    return addr;
	    
	    }
	    
	      
	    
	    bn -= NINDIRECT;
	    
	      
	    
	    if(bn < NINDIRECT * NINDIRECT){
	    
		    // Load level 2 indirect block, allocating if necessary.
	    
		    index1 = bn / NINDIRECT;
	    
		    index2 = bn % NINDIRECT;
	    
		    if((addr = ip->addrs[NDIRECT +  1]) ==  0)
	    
			    ip->addrs[NDIRECT +  1] = addr =  balloc(ip->dev);
	    
		    bp =  bread(ip->dev, addr);
	    
		    a = (uint*)bp->data;
	    
		    if((addr = a[index1]) ==  0){
	    
			    a[index1] = addr =  balloc(ip->dev);
	    
			    log_write(bp);
	    
		    }
	    
		    brelse(bp);
	    
	      
	    
		    bp =  bread(ip->dev, addr);
	    
		    a = (uint*)bp->data;
	    
		    if((addr = a[index2]) ==  0){
	    
			    a[index2] = addr =  balloc(ip->dev);
	    
			    log_write(bp);
	    
		    }
	    
		    brelse(bp);
	    
		    return addr;
	    
	    }
	    
	      
	    
	    bn -= NINDIRECT * NINDIRECT;
	    
	      
	    
	    if(bn < NINDIRECT * NINDIRECT * NINDIRECT){
	    
		    // Load level 3 indirect block, allocating if necessary.
	    
		    index1 = bn / (NINDIRECT * NINDIRECT);
	    
		    index2 = (bn % (NINDIRECT * NINDIRECT)) / NINDIRECT;
	    
		    index3 = bn % NINDIRECT;
	    
		    if((addr = ip->addrs[NDIRECT +  2]) ==  0)
	    
			    ip->addrs[NDIRECT +  2] = addr =  balloc(ip->dev);
	    
		    bp =  bread(ip->dev, addr);
	    
		    a = (uint*)bp->data;
	    
		    if((addr = a[index1]) ==  0){
	    
			    a[index1] = addr =  balloc(ip->dev);
	    
			    log_write(bp);
	    
		    }
	    
		    brelse(bp);
	    
	      
	    
		    bp =  bread(ip->dev, addr);
	    
		    a = (uint*)bp->data;
	    
		    if((addr = a[index2]) ==  0){
	    
			    a[index2] = addr =  balloc(ip->dev);
	    
			    log_write(bp);
	    
		    }
	    
		    brelse(bp);
	    
	      
	    
		    bp =  bread(ip->dev, addr);
	    
		    a = (uint*)bp->data;
	    
		    if((addr = a[index3]) ==  0){
	    
			    a[index3] = addr =  balloc(ip->dev);
	    
			    log_write(bp);
	    
		    }
	    
		    brelse(bp);
	    
		    return addr;
	    
	    }
	    
	    panic("bmap: out of range");
	    
    }

`bmap`함수는 인자로 받은 `inode`의 `bn`번째 block의 주소 값을 return 해준다. block이 없다면 allocate한 뒤 그 주소 값을 return한다.
`bn`의 값에 따라 할당해줄 위치를 선택해야 하는데,

1) `bn` <`NDIRECT` 인 경우
`addrs`의 `bn`번째 index에 그대로 direct block을 할당한다.

2) `NDIRECT` <= `bn` < `NDIRECT` + `NINDIRECT` 인 경우
1-level indirect block을 할당한다. 
계산 전에 `bn`에서 `NDIRECT`를 빼고, 
`addrs`의 `NDIRECT` + 1 번째 entry가 가리키는 block으로 들어가서 이 `bn` 값을 1-level index로 사용하면 된다.

3) `NDIRECT` + `NINDIRECT` <= `bn` < `NDIRECT` + `NINDIRECT` + `NINDIRECT` * `NINDIRECT` 인 경우
2-level indirect block을 할당한다.
마찬가지로 `bn`에서 `NDIRECT` + `NINDIRECT`를 빼고 `addrs`의 `NDIRECT` + 2번째 index가 가리키는 block으로 들어간 뒤 
- 1-level index:  `bn` / `NINDIRECT` 
- 2-level index: `bn` % `NINDIRECT`
 
	로 block을 찾아가면 된다.

4) `NDIRECT` + `NINDIRECT` + `NINDIRECT` * `NINDIRECT` <= `bn` < `NDIRECT` + `NINDIRECT` + `NINDIRECT` * `NINDIRECT` + `NINDIRECT`  *`NINDIRECT` * `NINDIRECT` 인 경우
3-level indirect block을 할당한다.
마찬가지로 `bn`에서 `NDIRECT` + `NINDIRECT` + `NINDIRECT` * `NINDIRECT`를 빼고
`addrs`의 `NDIRECT` + 3 번째 index가 가리키는 block으로 들어간 뒤

- 1-level index:  `bn` / (`NINDIRECT` * `NINDIRECT`) 
- 2-level index: (`bn` % (`NINDIRECT` * `NINDIRECT`)) / `NINDIRECT`
- 3-level index: `bn` % `NINDIRECT`

	로 해서 block을 찾아간다.

<br>

#### itrunc in fs.c

    static  void
    
    itrunc(struct inode *ip)
    
    {
    
	    int i, j, k;
	    
	    struct buf *bp, *bp2, *bp3;
	    
	    uint  *a, *b, *c;
	    
	      
	      
	    
	    for(i =  0; i < NDIRECT; i++){
	    
		    if(ip->addrs[i]){
	    
			    bfree(ip->dev, ip->addrs[i]);
	    
			    ip->addrs[i] =  0;
	    
		    }
	    
	    }
	    
	      
	    
	    if(ip->addrs[NDIRECT]){
	    
		    bp =  bread(ip->dev, ip->addrs[NDIRECT]);
	    
		    a = (uint*)bp->data;
	    
		    for(j =  0; j < NINDIRECT; j++){
	    
			    if(a[j])
	    
			    bfree(ip->dev, a[j]);
	    
		    }
	    
		    brelse(bp);
	    
		    bfree(ip->dev, ip->addrs[NDIRECT]);
	    
		    ip->addrs[NDIRECT] =  0;
	    
	    }
	    
	      
	    
	    if(ip->addrs[NDIRECT +  1]){
	    
		    bp =  bread(ip->dev, ip->addrs[NDIRECT +  1]);
	    
		    a = (uint*)bp->data;
	    
		    for(i=0; i< NINDIRECT; i++){
	    
			    if (a[i]){
	    
				    bp2 =  bread(ip->dev, a[i]);
	    
				    b = (uint*)bp2->data;
	    
				    for(j=0; j< NINDIRECT; j++){
	    
					    if(b[j]){
	    
						    bfree(ip->dev, b[j]);
	    
					    }
	    
				    }
	    
				    brelse(bp2);
	    
				    bfree(ip->dev, a[i]);
	    
			    }
	    
		    }
	    
		    brelse(bp);
	    
		    bfree(ip->dev, ip->addrs[NDIRECT +  1]);
	    
		    ip->addrs[NDIRECT +  1] =  0;
	    
	    }
	    
	      
	    
	    if(ip->addrs[NDIRECT +  2]){
	    
		    bp =  bread(ip->dev, ip->addrs[NDIRECT +  2]);
	    
		    a = (uint*)bp->data;
	    
		    for(i=0; i< NINDIRECT; i++){
	    
			    if (a[i]){
	    
				    bp2 =  bread(ip->dev, a[i]);
	    
				    b = (uint*)bp2->data;
	    
				    for(j=0; j< NINDIRECT; j++){
	    
					    if(b[j]){
	    
						    bp3 =  bread(ip->dev, b[j]);
	    
						    c = (uint*)bp3->data;
	    
						    for(k=0; k<NINDIRECT; k++){
	    
							    if(c[k])
	    
								bfree(ip->dev, c[k]);
	    
						    }
	    
						    brelse(bp3);
	    
						    bfree(ip->dev, b[j]);
	    
					    }
	    
				    }
	    
				    brelse(bp2);
	    
				    bfree(ip->dev, a[i]);
	    
			    }
	    
		    }
	    
		    brelse(bp);
	    
		    bfree(ip->dev, ip->addrs[NDIRECT +  2]);
	    
		    ip->addrs[NDIRECT +  2] =  0;
	    
	    }
	    
	      
	    
	    ip->size  =  0;
	    
	    iupdate(ip);
    
    }

`itrunc`는 사용이 끝난 inode를 완전히 deallocate 시키는 함수이다.
기존에 1-level indirect만 있었을 때는 direct node와 1-level indirect block들만 deallocate해주면 충분했지만, 이제는 2, 3- level indirect block들이 생겼기 때문에 이에 대한 처리를 추가로 해주어야 한다.


2-level indirect block인 경우 `addrs`의 `NDIRECT` + 1번째 entry를 확인해서 2-level까지 들어가서 block이 존재한다면 깊은 level의 block들부터 deallocate를 순서대로 해주도록 했다.

3-level도 2-level보다 depth가 한 단계 깊어진 점을 제외하면 크게 다르지 않다.
