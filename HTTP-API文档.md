此文档的宗旨为快速了解所有本程序的HTTP API接口。
注意：所有的请求都为POST请求。

## 通用
请求参数：
|  参数   | 类型  | 必须 | 备注 |
|  ----  | ----  |  ----  | ----  |
| key  | string | 是 | api_config.json 中设置的 key |

数据结构：
### V2RayUser
|  属性   | 类型  | 备注 |
|  ----  | ----  |  ----  |
| email  | string | 电子邮箱（用于标识） |
| uuid | string | UUID，就是V2Ray连接用的那玩意 |
| level | int | 用户等级，一般用于流量统计 |

## /sync
请求参数：
|  参数   | 类型  | 必须 | 备注 |
|  ----  | ----  |  ----  | ----  |
| data | V2RayUser[] | 是 | V2RayUser数组 |

响应参数：
|  参数   | 类型  |  备注 |
|  ----  | ----  |  ----  |
| success | bool | 是否成功 |
| msg | string OR array | success=true时，为Add User[] OK/ERR信息数组；success=false时，为错误字符串信息 |

## /addUser
请求参数：
|  参数   | 类型  | 必须 | 备注 |
|  ----  | ----  |  ----  | ----  |
| email  | string | 是 | 电子邮箱（用于标识） |
| uuid | string | 是 | UUID，就是V2Ray连接用的那玩意 |
| level | int | 否 | 用户等级，一般用于流量统计，默认为0 |

响应参数：
|  参数   | 类型  |  备注 |
|  ----  | ----  |  ----  |
| success | bool | 是否成功 |
| msg | string | 字符串信息 |

## /delUser
请求参数：
|  参数   | 类型  | 必须 | 备注 |
|  ----  | ----  |  ----  | ----  |
| email  | string | 是 | 电子邮箱（用于标识） |

响应参数：
|  参数   | 类型  |  备注 |
|  ----  | ----  |  ----  |
| success | bool | 是否成功 |
| msg | string | 字符串信息 |

## /traffic
请求参数：
|  参数   | 类型  | 必须 | 备注 |
|  ----  | ----  |  ----  | ----  |
| reset  | bool | 否 | 是否重置流量，默认为否 |

响应参数：
|  参数   | 类型  |  备注 |
|  ----  | ----  |  ----  |
| success | bool | 是否成功 |
| msg | string | success=true时，返回流量信息（需自行处理）；success=false时，返回错误信息 |

## /reboot
请求参数：无

响应参数：
|  参数   | 类型  |  备注 |
|  ----  | ----  |  ----  |
| success | bool | 是否成功 |
| msg | string | 字符串信息 |

说明：仅适用于 v2ray_install 一键安装，其他情况下不保证可用

## /status
请求参数：无

响应参数：
|  参数   | 类型  |  备注 |
|  ----  | ----  |  ----  |
| success | bool | 是否成功 |
| data | array | 服务器状态信息，包括 loadavg 和 uptime 两个属性 |