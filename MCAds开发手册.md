## I. 集成方式
```text
pod 'MCAds'
```

## II 配置

### 1. Api接口部分
```objc
  //--------api 数据传输部分必须实现-----------//

    __weak typeof(self) weakSelf = self;
    [MCAdsManager share].apiConfig.apiAdConfigMaterialCallBack = ^NSDictionary *(void) {
        NSString *path = [[NSBundle mainBundle] pathForResource:@"AdInfos_Baidu" ofType:@"json"];
        NSData *data = [NSData dataWithContentsOfFile:path];
        NSError *error;
        NSDictionary *dictionary = [NSJSONSerialization JSONObjectWithData:data options:NSJSONReadingMutableContainers error:&error];
        NSDictionary *dealDict = @{MC_DATA_SUCCESS: @(error ? NO : YES), MC_DATA_DICT: dictionary};
        return dealDict;
    };

    [MCAdsManager share].apiConfig.apiAdConfigMaterialSourceTypeCallBack = ^NSDictionary *(MCAdSourceType type) {
        __strong typeof(weakSelf) strongself = weakSelf;
        NSString *path = [strongself adSourceFileOfType:type];
        NSData *data = [NSData dataWithContentsOfFile:path];
        NSError *error;
        NSDictionary *dictionary = [NSJSONSerialization JSONObjectWithData:data options:NSJSONReadingMutableContainers error:&error];
        NSDictionary *dealDict = @{MC_DATA_SUCCESS: @(error ? NO : YES), MC_DATA_DICT: dictionary};
        return dealDict;
    };

    [MCAdsManager share].apiConfig.apiReqCustomAdsCallBack = ^NSDictionary *(NSInteger num) {
        NSString *path = [[NSBundle mainBundle] pathForResource:@"DataFlow_Custom_Ads" ofType:@"json"];
        NSData *data = [NSData dataWithContentsOfFile:path];
        NSError *error;
        NSDictionary *dictionary = [NSJSONSerialization JSONObjectWithData:data options:NSJSONReadingMutableContainers error:&error];
        NSDictionary *dealDict = @{MC_DATA_SUCCESS: @(error ? NO : YES), MC_DATA_DICT: dictionary};
        return dealDict;
    };
```

### 2. 样式部分
```objc
    //----------------Color------------------------------------//
//    [MCAdsManager share].colorConfig.colorI = ...
//    [MCAdsManager share].colorConfig.color... = ...
    //-----------------Font-------------------------//
//    [MCAdsManager share].fontConfig.fontI = ...

    //------------------Style----------------------------//
//    [MCAdsManager share].styleConfig.contentInset = [NSValue valueWithUIEdgeInsets:UIEdgeInsetsMake(5, 12, 5, 12)];
```

### 3. 启动配置
```objc
    [[MCAdsManager share] loadConfig];
```

```objc
    dispatch_async(dispatch_get_global_queue(0, 0), ^{
        [[MCAdsManager share] loadNextConfig];
    });
```

## III 接入广告
### 1.开屏
```objc
    [[MCAdsManager share].splashService showSplash];
```

### 2.信息流
#### 注册Cell
```objc
[self.tableView registerClass:[VideoCell class] forCellReuseIdentifier:[VideoCell identifier]];
```

#### TableDelegate 管理广告Cell
```ojbc

- (MCTableCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    MCDto *dto = self.dataVM.dataList[indexPath.row];
    if ([dto isKindOfClass:[MCAdDto class]]) {
        MCAdDto *adDto = (MCAdDto *) dto;
        MCAdBaseCell *cell = [self adSuiltCell:adDto.styleType container:self.tableView indexPath:indexPath adDto:adDto refer:nil];
        return (MCTableCell *)cell;
    } else {
       ...
    }
    return nil;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return self.dataVM.dataList.count;
}

- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    MCDto *dto = self.dataVM.dataList[indexPath.row];
    if ([dto isKindOfClass:[MCAdDto class]]) {
        MCAdDto *adDto = (MCAdDto *) dto;
        return [self adSuiltHeight:adDto.styleType];
    } else {
        return ...
    }
    return 0;
}
```

#### Datas
信息流的广告通过一定的配置插入到当前信息流
```json
"flowPage": {
    "start": 1,
    "interval": 3,
    "styleId": 1,
    "materialType": 1,
    "loop": true
  }
```
信息流广告管理具体如 DataFlowDataVM.m line 30
```objc
    self.dataList = [self.adDecorate wrapAdsWithList:self.dataList adJoint:[MCAdJointDto createDto:dictionary[kAdJointKey]]];
```