1. $ < temp.txt (그냥 리다이렉션만)


=> 


처리를 하긴하는듯. temp.txt 라는 파일이 없을때는
bash: temp.txt: No such file or directory
라는 에러.
temp.txt 라는 파일이 있을 때는 아무 에러 없이 아무 출력없이 처리됨.






2. ls > temp3.txt (처리 순서가 무엇이 먼저인가?)


=>


ls > temp3.txt

cat temp3.txt

temp2.txt

temp3.txt

temp.txt



놀랍게도 cat temp3.txt 로 찍어보면 temp3.txt 까지 입력되어있다.
즉, 리다이렉션되는 파일을 미리 만들어놓고 이후에 명령어를 처리한다는 것을 알 수 있다.






3. cat < temp.txt < temptt.txt < temp3.txt 다수 stdin (리다이렉션은 언제 처리되는가?)


=> 


가장 마지막에 있는 것을 기준으로 처리하는데, 중간에 처리를 안하는것은 또 아니다.
왜냐하면 
cat < temp.txt < temptt.txt < temp3.txt 이런식으로 중간에 존재하지 않는 파일을 집어넣었을 때는,

bash: temptt.txt: No such file or directory

에러를 출력하고 종료한다.

즉, 명령어 (cat)을 처리하기 전에 리다이렉션부터 처리가 모두 된 상태로 stdin (fd = 0) 를 먼저 준비하고, 이후에 

cat 을 처리하는 것으로 예상된다.






4. ls > temp.txt > temp2.txt 


=> 


이제 어느정도 리다이렉션 처리에 대해서 예상이 되는데, 우선 리다이렉션 대상이 되는 것은 모두 파일이 만들어진다.

이후 가장 오른쪽에 있는 파일을 기준으로 들어간다.

따라서

cat temp2.txt

temp2.txt

temp.txt


cat temp.txt -> 아무것도 없음.

ls

temp2.txt  temp.txt

이런 상황이 된다.







5. echo "asdfas n enfin" | grep a < temp.txt


=> 


사실상 | 은, 앞에 처리된 명령어가 뒤 명령에 대한 stdin 으로 온다는 뜻이므로 가장 마지막에 들어온 temp.txt 을 기준으로

처리 될 것을 예상 할 수 있다.





6. ls > temp.txt -al


=> 


과연 temp.txt 에는 ls 가 들어있을 것인가? ls -al 가 들어있을 것인가?

놀랍게도

cat temp.txt

total 8

drwxrwxr-x 2 honlee honlee 4096 Mar 21 17:15 .

drwxrwxr-x 6 honlee honlee 4096 Mar 21 16:53 ..

-rw-rw-r-- 1 honlee honlee    0 Mar 21 17:15 temp.txt






7. > temp.txt ls -al


=>


놀랍게도 결과는 아래와 같다.

cat temp.txt

total 8

drwxrwxr-x 2 honlee honlee 4096 Mar 21 17:18 .

drwxrwxr-x 6 honlee honlee 4096 Mar 21 16:53 ..

-rw-rw-r-- 1 honlee honlee    0 Mar 21 17:18 temp.txt







8. < t1 cat > t5 > t6 -e < t2 > t7


=>


이쯤되면 슬슬 감이 잡힌다.

cat 의 stdin 은 마지막으로  < 로 리다이렉션된 t2 일 것이고, cat 의 stdout 은 마지막으로 > 로 리다이렉션된 

t7 일 것이다.


즉 bash 의 명령처리는

아마도 다음과 같다고 예상 할 수 있다.


기준은 아마도 | 와 ; 를 기준으로 명령집합을 실행하는 듯 하다.


1. 리다이렉션을 먼저 처리한다. 이때 > 과 < 는 각각 처리하는데, > 를 처리할때 1번 > 은 앞의 | 가 있을 경우 | 로 한다.


1.1 > 를 처리 할때, stdout 으로 들어갈 파일들은 미리 다 만들어 둔다. 미리 다 만들어는 두지만 가장 마지막으로 들어온 > 에 결과를 넣는다.


1.2 < 를 처리 할 때, | 로 들어온 것이 가장 첫번째 인데, 어찌 되었던 가장 마지막으로 들어온 input 을 기준으로 처리한다.


또한 아마도, 리다이렉션들을 모두 처리한 후, 어딘가에 in, out 에 대한 fd 만 저장해두고 이제 리다이렉션 관련은 모두 제거하는듯 하다.


따라서 리다이렉션 처리 후는 

cat -e 만 남는데, 이런 상태에서 명령을 그대로 처리 하는 듯 하다.

만약 리다이렉션 처리 후 아무것도 남아있지 않다면, 사실상 bash 에 대고 엔터치는것과 같으므로 아무것도 처리안하는 것처럼 보이는 것이다.

또한 모든 명령에 대한 처리는 fd로 받는데, 이것이 리다이렉션 되거나, ; 명령을 만나서 stdout 으로 나가게 되면, 해당 fd 는 초기화 되는

것 같다.


< t1 -e > t5 cat > t6 < t2 > t7

-e: command not found

위와 같이 -e 가 먼저 나왔을 경우, -e를 명령어로 인식하여 command 가 없다고 에러가 뜬다.

따라서 각각의 명령 처리는 | 와 ; 를 기준으로 나눠서 처리하되, 반드시 결과는 fd 로 만들어 둔다. 만약 이 명령이 ; 로 끝났다면,

결과로 받아둔 fd를 출력한다, 그 외에는 반드시 명령을 처리 할때 결과로 받아둔 fd 는 stdin 으로 취급한다.