# ControlValueAccessor 重點 Q&A

> 寫完後，若寫知道答案，可 mail joeyou30140@gmail.com，將會利用週末時間進行回覆。

## 一、請簡單說明註冊後，拿到這兩個函式 ( this.onChange / this.onTouched )，何時會被使用，且作用分別為何?

```javascript  
  registerOnChange(fn: any): void {
    this.onChange = fn;
  }

  registerOnTouched(fn: any): void {
    this.onTouched = fn;
  }
```  

## 二、請簡單說明 writeValue 何時會被觸發?，且被觸發後需要做哪些事情?

```javascript 
  writeValue(value: any): void {
    do something...
  }
``` 

## 三、請簡單說明 setDisabledState 何時會被觸發?，且被觸發後需要做哪些事情?

```javascript 
  setDisabledState(isDisabled: boolean): void {
    do something...
  }
``` 

## 四、請說明從自製表單元件內部拿到的 ngControl，相當於是拿到什麼東西?
 
```javascript 

  ngControl: NgControl;

  constructor(
    private inj: Injector
  ) {
  }

  ngOnInit(): void {
    this.ngControl = this.inj.get<NgControl>(NgControl);
  }
``` 