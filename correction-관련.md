correction


Simple Command
- Execute a simple command with an absolute path like /bin/ls or any other command without options
 Yes
 No
Arguments
- Execute a simple command with an absolute path like /bin/ls or any other command with arguments but without quotes and double quotes
- Repeat multiple times with different commands and arguments
 Yes
 No
echo
- Execute the echo command with or without arguments or options
- Repeat multiple times with different arguments
 Yes
 No
exit
- Execute exit command with or without arguments
- Repeat multiple times with different arguments
- Don't forget to relaunch the minishell
 Yes
 No
Return value of a process
- Execute a simple command with absolute path like /bin/ls or any other command with arguments but without quotes and double quotes then execute echo $?
- Check the printed value. You can repeat the same in bash and compare it.
- Repeat multiple times with different commands and arguments, use some failing commands like '/bin/ls filethatdoesntexist'
 Yes
 No
Semicolons
- Execute multiple simple commands with absolute path with arguments but separate them with semicolons
- Repeat multiple times with different commands and don't forget to try with or without whitespaces around the semicolons
 Yes
 No
Signals
- Try ctrl-C in an empty prompt
- Try ctrl-\ in an empty prompt
- Try ctrl-D in an empty prompt
- Try ctrl-C in a prompt after you wrote some stuff
- Try ctrl-D in a prompt after you wrote some stuff
- Try ctrl-\ in a prompt after you wrote some stuff
- Try ctrl-C after running a blocking command like cat or grep without arguments
- Try ctrl-\ after running a blocking command like cat or grep without arguments
- Try ctrl-D after running a blocking command like cat or grep without arguments
- Repeat multiple times with different commands
 Yes
 No
Double Quotes
- Execute a simple command with absolute path with arguments but this time double quotes (you should include whitespaces and semicolons in the quotes)
- Think about empty arguments or a weird use of '\'
- Do not try multiline strings
 Yes
 No
env
- Check if env shows you the current environment variables
 Yes
 No
export
- Export environment variables, create new ones and replace old ones
- Check them with env
 Yes
 No
unset
- Export environment variables, create new ones and replace old ones
- Use unset to remove some of them
- Check the result with env
 Yes
 No
Environment Variables
- Execute echo with some $ variables as arguments
- Check if double quotes around $ variables is working correctly (like in bash)
 Yes
 No
cd
- Use the command cd to move the working directory and check if you are in the right directory with /bin/ls
- Repeat multiple times with working and not working cd
- try '.' '..' as arguments too
 Yes
 No
pwd
- Use the command pwd
- Repeat multiple times in multiple directories
 Yes
 No
Relative Path
- Execute commands but this time use a relative path
- Repeat multiple times in multiple directories with complex relative path (lots of ..)
 Yes
 No
Environment Path
- Execute commands but this time without any path. (ls, wc, awk etc...)
- Unset the $PATH and check if it is not working anymore
- Set the $PATH to a multiple directory value (directory1:directory2) and check that directories are checked in order from left to right
 Yes
 No
Simple Quotes
- Execute commands with simple quotes as argument
- Try empty arguments
- Try environment variables, whitespaces and semicolons in the simple quotes
 Yes
 No
Redirection
- Execute commands with redirections < and/or >
- Repeat multiple times with different commands and arguments and sometimes change > with >>
- Check if multiple of the same redirections fail
 Yes
 No
Pipes
- Execute commands with pipes like 'cat file | grep bla | more'
- Repeat multiple times with different commands and arguments
- Try some failing commands like 'ls filethatdoesntexist | grep bla | more'
- Try to mix pipes and redirections.
 Yes
 No
Go Crazy
- Execute commands that should not work like 'dsbksdgbksdghsd' and check if the shell doesn't crash and prints an error
- Try to execute a really really really long command with a ton of arguments
- Have fun with that beautiful minishell and enjoy it
 Yes
 No
Bonus
We will look at your bonuses if and only if your mandatory part is excellent. This means that you must complete the mandatory part, beginning to end, and your error management must be flawless, even in cases of twisted or bad usage. So if you didn't score all the points on the mandatory part during this defence bonuses will be totally ignored.
double left redirection
- Check if << is working fine
 Yes
 No
Line editing
- Can we move the cursor left and right and edit the line by inserting or deleting characters at cursor location
- Can we navigate through history with up and down
- Can we copy paste all/part of a line using a key sequence
- Can we move word by word with ctrl+left or ctrl+right
- Go directly to the beginning or the end of the line with home or end
- Write and edit commands with multilines
Rate it from 0 (failed) through 5 (excellent)
And, Or
- Use &&, || and parenthesis with commands and check if it works like bash
- For each working flag give 1 point
- If all flags are working give 1 bonus point
Rate it from 0 (failed) through 5 (excellent)
WildCard
- Use wildcards in arguments
- Try things like */*
- Go crazy with wildcards
 Yes
 No
-/ bin / ls와 같은 절대 경로로 간단한 명령을 실행하거나 옵션없이 다른 명령을 실행합니다.
 예
 아니
인수
-/ bin / ls와 같은 절대 경로를 사용하여 간단한 명령을 실행하거나 인수가 있지만 따옴표와 큰 따옴표가없는 다른 명령을 실행합니다
.-다른 명령과 인수를 사용하여 여러 번 반복합니다.
 예
 아니
에코
-인수 또는 옵션을 사용하거나 사용하지 않고 echo 명령을 실행합니다
.-다른 인수로 여러 번 반복합니다.
 예
 아니
출구
-인수를 사용하거나 사용하지 않고 종료 명령 실행
-다른 인수로 여러 번 반복
-미니 셸을 다시 시작하는 것을 잊지 마십시오.
 예
 아니
프로세스의 반환 값
-/ bin / ls와 같은 절대 경로로 간단한 명령을 실행하거나 인수가 있지만 따옴표와 큰 따옴표없이 다른 명령을 실행 한 다음 echo $?
-인쇄 된 값을 확인하십시오. bash에서 똑같이 반복하고 비교할 수 있습니다.
-다른 명령과 인수로 여러 번 반복하고 '/ bin / ls filethatdoesntexist'와 같은 실패한 명령을 사용하십시오.
 예
 아니
세미콜론
-인수가있는 절대 경로를 사용하여 여러 개의 간단한 명령을 실행하지만 세미콜론으로 구분합니다
.-다른 명령으로 여러 번 반복하고 세미콜론 주위에 공백을 사용하거나 사용하지 않고 시도하는 것을 잊지 마십시오.
 예
 아니
신호
-빈 프롬프트에서 ctrl-C
시도- 빈 프롬프트 에서 ctrl- \ 시도- 빈 프롬프트 에서
ctrl-D
시도
- 내용을 작성한 후 프롬프트에서 ctrl-C 시도-후 프롬프트에서 ctrl-D 시도 몇 가지 물건 쓴
당신은 몇 가지 물건을 쓴 후 프롬프트에서 \ CTRL- 시도 -
- 시도의 CTRL-C를 인수없이 고양이 또는 그렙 같은 차단 명령을 실행 한 후
- 인수없이 고양이 또는 그렙 같은 차단 명령을 실행 한 후 \ CTRL- 시도
- 시도를 인수없이 cat 또는 grep과 같은 차단 명령을 실행 한 후 ctrl-D-
다른 명령으로 여러 번 반복
 예
 아니
큰 따옴표
-인수가있는 절대 경로를 사용하여 간단한 명령을 실행하지만 이번에는 큰 따옴표 (따옴표 안에 공백과 세미콜론을 포함해야 함)
-빈 인수 또는 '\'의 이상한 사용을 고려하십시오
.-여러 줄 문자열을 사용하지 마십시오.
 예
 아니
env
-env가 현재 환경 변수를 표시하는지 확인
 예
 아니
수출
-환경 변수 내보내기, 새 변수 생성 및 이전 변수 교체
-env로 확인
 예
 아니
설정 해제
-환경 변수 내보내기, 새 변수 생성 및 이전 변수 교체
-unset을 사용하여 일부 제거-env로
결과 확인
 예
 아니
환경 변수
-일부 $ 변수를 인수로 사용하여 echo 실행-$ 변수
주위의 큰 따옴표가 올바르게 작동하는지 확인하십시오 (bash에서와 같이).
 예
 아니
CD
-cd 명령을 사용하여 작업 디렉토리를 이동하고 / bin / ls로 올바른 디렉토리에 있는지 확인하십시오
.-작동하고 작동하지 않는 cd로 여러 번 반복하십시오
. '..'도 인수로 사용
 예
 아니
암호
-pwd 명령 사용
-여러 디렉토리에서 여러 번 반복
 예
 아니
상대 경로
-명령을 실행하지만 이번에는 상대 경로를 사용합니다
.-복잡한 상대 경로 (많은 ..)가있는 여러 디렉터리에서 여러 번 반복합니다.
 예
 아니
환경 경로
-이번에는 경로없이 명령을 실행합니다. (ls, wc, awk 등 ...)
-$ PATH를 설정 해제하고 더 이상 작동하지 않는지 확인합니다
.-$ PATH를 여러 디렉터리 값 (directory1 : directory2)으로 설정하고 디렉터리가 왼쪽에서 순서대로 확인되는지 확인합니다. 권리
 예
 아니
간단한 인용문
-간단한 따옴표를 인수로 사용하여 명령을 실행합니다
.-빈 인수를 사용해보십시오.- 간단한 따옴표에
환경 변수, 공백 및 세미콜론을 사용하십시오.
 예
 아니
리디렉션
-리디렉션 <및 / 또는>을 사용하여 명령 실행
-다른 명령 및 인수로 여러 번 반복하고 때때로 >>를 사용하여 변경>
-동일한 리디렉션이 여러 번 실패하는지 확인
 예
 아니
파이프
- 'cat file | grep bla | more '
-다른 명령과 인수로 여러 번 반복
-'ls filethatdoesntexist | grep bla | more '
-파이프와 리디렉션을 혼합 해보십시오.
 예
 아니
미치다
- 'dsbksdgbksdghsd'와 같이 작동하지 않아야하는 명령을 실행하고 셸이 충돌하지 않고 오류를 인쇄하는지 확인합니다
.-수많은 인수를 사용하여 정말 정말 긴 명령을 실행 해보세요 .-아름다운 미니 셸을
재미있게 즐기고 즐기세요.
 예
 아니
보너스
귀하의 필수 부분이 우수한 경우에만 귀하의 보너스를 검토합니다. 즉, 처음부터 끝까지 필수 부분을 완료해야하며 뒤틀 리거나 잘못된 사용의 경우에도 오류 관리가 완벽해야합니다. 따라서이 방어 보너스 중 필수 부분의 모든 점수를 얻지 못하면 완전히 무시됩니다.
이중 왼쪽 리디렉션
-<<가 잘 작동하는지 확인
 예
 아니
라인 편집
-커서 위치에 문자를 삽입하거나 삭제하여 커서를 좌우로 이동하고 줄을 편집
할 수 있습니까 ? -위아래로 히스토리를 탐색 할 수 있습니까 ? -
키 시퀀스를 사용하여 줄의 전체 / 일부 붙여 넣기를 복사
할 수 있습니까?-이동할 수 있습니까? ctrl + left 또는 ctrl + right를 사용하여 단어 단위로-home
또는 end를 사용하여 줄의 시작 또는 끝으로 직접 이동-여러 줄로
명령 작성 및 편집
0 (실패)부터 5 (우수)까지 평가
그리고, 또는
-&&, || 괄호와 명령을 사용하여 bash처럼 작동하는지 확인합니다
.-각 작업 플래그에 대해 1 점을 제공합니다
.-모든 플래그가 작동 중이면 1 점을 추가합니다.
0 (실패)부터 5 (우수)까지 평가
와일드 카드
-인수에 와일드 카드 사용
-* / *와 같은 시도
-와일드 카드 사용



- 위 컬렉션 예제를 모아놓음.

https://pastebin.com/xSZVtWzU


