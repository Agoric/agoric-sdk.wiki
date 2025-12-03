We have [postponed metering](https://github.com/Agoric/agoric-sdk/pull/4222), but we do charge by message size. So our contracts should be designed to limit work to be proportional to message size, or perhaps O(messageSize * log^k(messageSize)).

See also:
 - [resource-exhaustion](https://github.com/Agoric/agoric-sdk/labels/resource-exhaustion) issues
 - [performance](https://github.com/Agoric/agoric-sdk/labels/performance) issues, for example [#6652](https://github.com/Agoric/agoric-sdk/issues/6652) or generally: [#6041](https://github.com/Agoric/agoric-sdk/issues/6041)


a catalog of related problems: [Accidentally Quadratic](https://accidentallyquadratic.tumblr.com/)