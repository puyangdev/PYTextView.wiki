1.如何使用PYTextView
`   PYTextView *textView = [[PYTextView alloc]initWithFrame:CGRectMake(40, 40, 200, 300)];
    textView.placeholder = @"placeholder 的颜色为浅灰色";
    textView.placeholderColor=[UIColor lightGrayColor];
    [self.view addSubview:textView];
    self.view.backgroundColor=[UIColor lightGrayColor];
`