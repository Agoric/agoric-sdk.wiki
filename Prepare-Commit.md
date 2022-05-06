_roughly..._

An input validation bug (_IOU link_) led to a whole AMM pool getting wedged. Eek! How do we prevent that?!

 - prepare: validate inputs (see `assert.type`, `assertProposalShape`, pattern `fit`, ...)
 - commit: `reallocate`...
   - if not atomic: surround with `try / catch`
     - in the catch, kill the vat. Death before confusion!
