_roughly..._

 - prepare: validate inputs (see `assert.type`, `assertProposalShape`, pattern `fit`, ...)
 - commit: `reallocate`...
   - if not atomic: surround with `try / catch`
     - in the catch, kill the vat. Death before confusion!
