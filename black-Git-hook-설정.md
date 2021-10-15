## black Git hook 설정


### black 설치

```bash
pip install black
```



### pre-commit 설치

```
pip install pre-commit
```



### .pre-commit-config.yaml 파일 생성 (dev pull 받은 경우 진행 X)

```bash
repos:
  - repo: https://github.com/psf/black
    rev: stable
    hooks:
      - id: black
```



### git hook install

```
$ pre-commit install
pre-commit installed at .git/hooks/pre-commit
```



끝