signature pad github 에서 찾아본 코드인데 resizeCanvas() function 을 참고하면 좋을것 같습니다.

https://github.com/szimek/signature_pad/blob/267935b1d147367225a9a8c0a216973111bf6e65/docs/js/app.js#L32

문제라고 보여지는건 canvas 의 사이즈를 결정하는 css 가 줄여져있거나 이동이 되어 있거나 하는거 같은데
그렇게 위치/크기가 변할때마다 

```
// 창 크기 변동시 resizeCanvas() 를 실행

window.addEventListener('resize', resizeCanvas);

resizeCanvas();
```

또
`signaturePad.clear();` 를 이용해서 한번씩 초기화 해보는 것도 좋을 것 같습니다.