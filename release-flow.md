* 采用主干开发，分支发布的模式进行，主干保证最新代码，分支按release verison（也就是milestone）来发布，保证一个版本对应一个分支，主干做开发使用；
* 在开发过程中，所有开发人员基于trunk进行开发,比如要发布V1.0(大版本，也就是包含new feature的版本)版本的产品,到trunk上的内容稳定后,版本达到了要release的要求,这时从trunk上开分支出来,我们可以称这个V1.0分支上的内容为pre- release版,此时这个V1.0分支只为fixbug, 除非有必须要加的新功能.这个时候呢,大部分的开发人员就可以在trunk上开发下一次的发布, 而只需要少部分开发人员基于V1.0分支fix bug.在版本发布后将release branch 合并到trunk；
* 在某一release上线后，针对这个version的bug fix，也请从trunk切一个分支出来，并与一个github的milestone对应，知道bug fix完成后，发布并merge会trunk；
* 当有某项工作量巨大的new feature或结构变化时，我们可能需要一段时间才能发布该版本，为不影响正常的release计划，也为保证trunk是开发中的稳定版本，可以从trunk上切一个dev branch专门用于该项工作，作为开发branch，同时也有对应的milestone在gihub上，当开发工作趋于完成或代码区域稳定时，将该开发branch merge回trunk，并切一个release branch进行bugfix进行release；
* 总结一下就是，trunk上是正在开发的稳定版本，release branch上是可用于release的稳定版本，当我们要进行某项重大版更，并不能在短期内保证问题版本的提交时，请从trunk上切开发的branch；
* 注意：
1. 我们的所以工作都是从trunk上开始的，当在开发过程中发现需要新建一个工程时，请先在trunk新建目录后再切到对应的分支上去，不要直接在branch上新建；
1. 由于我们的产品目前还没问完全定性或稳定，每次修改的工程可能都比较多，切我们人手较少，所以目前是整体的切release branch，待产品发布初版后，各部分达到独立release的条件后，考虑按服务或组件进行单独release。
