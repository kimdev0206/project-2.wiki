## 배경

folder-structure 브랜치의 PR 은 오랫동안 해결이 되지 않았습니다. 그동안 api-work-on 브랜치를 작업해왔고, PR 을 보내려 합니다.

api-work-on 브랜치의 PR 을 위해, 이와 무관한 folder-structure 브랜치의 작업들 (B1, B2, B3) 은 제외시키고 싶습니다.

api-work-on 브랜치를 main 브랜치의 최신 커밋으로 되돌리려 하지만, 사라지는 B1, B2, B3 커밋은 api-work-on 브랜치의 작업에 필요한 파일을 가지고 있습니다. 만약, PR 이 진행되면서 수정 커밋을 생성할 때 필요합니다.

![image](https://github.com/yongki150/project-2-repo/assets/53007747/312506ba-8265-4f38-8f86-c1d3361710f4)

## 잠정적 결론

이런 상황에서 api-work-on 브랜치의 PR용 브랜치(api)를 생성합니다. 

api 브랜치는 main 브랜치의 최신 커밋으로 되돌립니다. 

다음으로, git cherry-pick 으로 api-work-on 브랜치 작업들 (P1, P2) 만 가져옵니다. 이 상황에서 P1 프라임과 P2 프라임으로 변경됩니다. 그 이유는 api 브랜치에는 B1, B2, B3 커밋이 없는데, P1, P2 커밋이 연관된 파일을 필요합니다. 즉, api-work-on 브랜치에서 P1, P2 는 어떠한 파일을 수정하는 내용을 담고 있다면, api 브랜치는 새로운 파일이라는 내용으로 변질 될 수 있습니다.