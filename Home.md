Welcome to the TelegramDoc wiki!

1.TGAppDelegate.mm 文件

1.1 感应器监控方法 line[572-602]  
_deviceProximityListeners = [[TGHolderSet alloc] init];  
_deviceProximityListeners.emptyStateChanged = ^(bool listenersExist)

文件存储:  
- (NSString *)dataStoragePath {
    return [TGAppDelegate documentsPath];
}  
- (NSString *)dataCachePath {
    return [TGAppDelegate cachePath];
}  

图片下载管理类  
TGImageDownloadActor

//状态引擎
telegraph = [[TGTelegraph alloc] init];  
app入口的root类  
在TGRootController.m的init方法中可以添加自定义controller  
TGPresentation页面配置类  

TGMainTabsController  
- (void)setSelectedIndex:(NSUInteger)selectedIndex 修改启动选中的index
