참고 링크: [https://docs.wandb.ai/guides/integrations/huggingface](https://docs.wandb.ai/guides/integrations/huggingface)

### 1. 먼저, `pip install wandb`로 wandb를 설치합니다.

![1](https://user-images.githubusercontent.com/43112548/135233193-974520be-ebea-4bc9-acd8-fcbf4e8d2931.png)

서버에서 처음 wandb를 설치하고

`python train.py`로 실행하면 위와 같은 창이 뜹니다.

2번을 선택해주세요!

### 2. wandb 사이트의 setting에서 project defaults를 ai_esg로 설정해주세요.

![2](https://user-images.githubusercontent.com/43112548/135233353-7d6d934a-b5df-46df-bd7a-7ae3212c927d.png)

### 3. 똑같이 setting에서 api키를 복사하고 터미널에 붙여넣습니다.

![3](https://user-images.githubusercontent.com/43112548/135233356-53d2fc70-ed71-461b-a889-c5077426d75b.png)

![4](https://user-images.githubusercontent.com/43112548/135233361-19619f4d-7bb4-437d-9451-c211b243a023.png)

### 4. huggingface는 프로젝트를 따로 생성하지 않아도 자동으로 wandb 프로젝트를 생성합니다.

project이름을 따로 지정하지 않을 경우 'huggingface'라는 이름으로 프로젝트가 생성됩니다. 

따라서, 다른 프로젝트 명으로 tracking 하기 위해 환경변수를 설정해야 합니다.

(참고: [https://devpouch.tistory.com/125](https://devpouch.tistory.com/125))

```bash
vim /etc/bash.bashrc
```

파일의 맨 마지막에 `export WANDB_PROJECT=KLUE` 를 추가해 줍니다.

![5](https://user-images.githubusercontent.com/43112548/135233370-bc223a41-238c-43c4-b22b-1daae781fc21.png)

i : 현재 커서위치에서 수정

[esc] + :wq: 저장하고 나가기

터미널을 껐다 켜면 적용됩니다.

### 5. 이제 train.py로 학습 시 자동으로 ai-esg/KLUE 프로젝트에 tracking됩니다!

train.py의 argument로 --run_name 을 지정해주시면 실험 이름을 변경할 수 있습니다.

ex) python train.py --run_name JDG_tokenizer_test`

naming convention에 대해서는 더 얘기 나눠보면 좋겠습니다.

tracking을 안하고 그냥 test만 하고 싶을 때는

`wandb offline`

하고 돌리면 됩니다.

다시 tracking하고 싶으면,

`wandb online`






