This module adds a generic proof-of-work enabled Block to blockChainLib called GenericProvenBlock.

<pre>
/**
 * GenericProvenBlock: GenericProvenBlock is like the GenericBlock from blockChainLib in almost every way, except that this runs a proof-of-work algorithm, while GenericBlock does not.
 * @param       {array} blockChain  Documented in blockChainLib.
 * @param       {number} difficulty Sets the difficulty of the proof-of-work algorithm. Be careful, as setting the difficulty too high will make it impossible to solve within hackmud's time limits. I will likely implement a way to solve over multiple runs in the future.
 * @param       {object} data       The property "data" is set to this value. This is the property that usually changes between block types.
 * @constructor
 */
</pre>