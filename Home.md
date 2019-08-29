Welcome to the TelegramDoc wiki!

1.TGAppDelegate.mm 文件

1.1 感应器监控方法 line[572-589]
  _deviceProximityListeners = [[TGHolderSet alloc] init];
  _deviceProximityListeners.emptyStateChanged = ^(bool listenersExist)
