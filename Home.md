# Hyperledger

namespace org.acme.sample

asset Account identified by accountId {
  o String accountId
  --> Cusomer owner
  o Double balance
}

participant Cusomer identified by cusomerId {
  o String cusomerId
  o String firstName
  o String lastName
}

transaction AccountTransfer {
  --> Account from
  --> Account to
  o Double amount
}