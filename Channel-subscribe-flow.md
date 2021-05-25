## Sequence when subscribing a Salt minion

1. Schedule a `SubscribeChannelsAction` from the UI
2. Taskomatic (`MinionActionExecutor`) will pick up the action at the scheduled time
3. For each minion, generate new inactive channel access tokens (with the `valid` flag set to `false`) and persist these tokens into the db. (`SaltServerActionService.subscribeChanelsAction`)
4. Call `state.apply channels` and pass the new access tokens in the pillar data. This will create/update the zypper `.repo` files on the minion
5. Commit immediately after calling `state.apply channels` to make sure the return event will find the tokens in the db
6. The minion returns the result of applying the `channels` state. This is handled by Tomcat ('SaltUtils.handleSubscribeChannels`)
7. If the return event is successful:
   1. The minion is subscribed to the new channels (`SystemManager.updateServerChannels`)
   2. A `ChannelsChangedEventMessage` event is fired. The next steps are done asynchronously (`SystemManager.updateServerChannels`)
   3. An update of the errata cache is triggered (`ChannelsChangedEventMessageAction.execute`)
   4. The pillar data is refreshed (`ChannelsChangedEventMessageAction.execute`)
   5. The channel access tokens created in step 1 are activated by setting the `valid` flag to `true` (`ChannelsChangedEventMessageAction.execute`)

## Sequence when subscribing a traditional client

1. Schedule a `SubscribeChannelsAction` from the UI
2. Taskomatic (`MinionActionExecutor`) will pick up the action at the scheduled time even for traditional clients
3. The change is made in the db to subscribe the traditional client to the new channels
4. A `ChannelsChangedEventMessage` event is fired. The next steps are done asynchronously
5. Look for missing product packages on the traditional clients and schedule an action to install these if needed