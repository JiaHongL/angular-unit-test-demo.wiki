# Angular Unit Test 重點 Q&A

> [相關範例參考](https://github.com/JiaHongL/angular-unit-test-demo)

> 寫完後，若寫知道答案，可 mail joeyou30140@gmail.com，將會利用週末時間進行回覆。

## Q1. 如何單獨 跑某個 spec 和 跳過某個 spec ?

<br>

## Ans:

<br>

## Q2. 請說明 TestBed.configureTestingModule({...}) 的作用為何？ 且可視為 Angular 哪個部分？

<br>

## Ans:

<br>

## Q3. 請說明 beforeEach 和 afterEach 的區別，且各別適合在裡面寫哪些類型的程式碼？

<br>

## Ans:

<br>

## Q4. 如何抓取測試時的元素，如： Html button。

<br>

## Ans:

<br>

## Q5. 如何抓取測試時的子元件，如： <app-button></ app-button>。

<br>

## Ans:

<br>

## Q6. 撰寫測試的時候，如何觸發 click / focus / blur ? (請使用 button 與 input 示範)

<br>

## Ans:

<br>
 
## Q7. 當元件的值發生改變時，如何手動觸發畫面的變更偵測，若是要隨自動觸發，需如何啟用？

<br>

## Ans:

<br>

## Q8. 如何使用 jasmine 的 spy 去測試 button 元件上的 buttonClick.emit Event？
```
html
<button
  (click)="buttonClick.emit({})">
  <ng-content></ng-content>
</button>

ts
export class ButtonComponent implements OnInit {
  @Output() buttonClick = new EventEmitter<any>();
}
```

## Ans:

<br>

## Q9. 如何撰寫以下這段異步程式碼的單元測試？

```
data = 0;

asyncFunction(){
  setTimeout(()=>{
    this.data = 1;
  },2000)
}
```

<br>

## Ans:

<br>

## Q10. 當測試的元件無法單獨測試時(必須被放到其它元件才能使用)，此時要如何撰寫單元測試？

<br>

## Ans:

<br>

## Q11. Angular 可以利用 DI 的特性，把 api service 換成 mock service，但如果是利用 Jasmine 的 Spy，要如何模擬 Api response 的時候的成功與失敗？(需根據不同值產生成功與失敗的回應)  
 
```
  // 直接替換成另一隻 mock 的 service
  providers: [
    { provide: ApiService, useExisting: MockApiService }
  ]
```

<br>

## Ans:

<br>

## Q12. 如何測試父元件內使用的子元件，有被正確的綁定@input。

```

// parent.component.html

<app-table
  [data]="list"
  (searchButtonClick)="search()"
></app-table>
```

```

// parent.component.ts

export class ParentComponent implements OnInit {

  list = [];

  constructor(){}

  search(){
    ...do something
  }

}
```

<br>

## Ans:

<br>

## Q13. 承12題，如何測試父元件內使用的子元件，有被正確的綁定@output，請示範兩種方式。

<br>

## Ans:

<br>


## Q14. 當未來跑單元測試時，但測試未通過，此時需要思考哪些事情？

<br>

## Ans:

<br>


