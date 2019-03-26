## Golang如何实现Java的动态代理类功能？
其实这个问题也还好解决，有很多优秀的项目中使用的一种套路是：
```go
type V1 struct {
    Name string
}

func New(name string, opts ...Option) *V1 {
    opt := &option{}
    for o := range opts {
        o(opt)
    }
    // .... opt
}

func (v *V1) Do() {
    if v.opt.preFunc != nil {
        v.opt.preFunc()
    }
    // .....
    if v.opt.postFunc != nil {
        v.opt.postFunc()
    }
}

type Option func(opt *option)

type option struct {
    timeoutSec int64
    preFunc func()
    postFunc func()
}
```
汇总一句话依赖变参+函数指针