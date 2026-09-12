The design splits each Gunter's data into intrinsic state (type, sound, identical across many instances, so it is stored once inside FlyweightImp) and extrinsic state (x, y, unique per instance, so it remains in the lightweight context of GunterPosition and is passed to Flyweight only when needed, never stored in it).

This division is what allows reuse: an object can only be shared if what it contains never changes between uses. FlyweightFactory enforces this by checking its pool before creating a FlyweightImp: a given type is only constructed once and then reused for each future request with that key. Since there are only 2 type values, the Flyweight count can never exceed 2, no matter how many GunterPosition contexts are created (one per Gunter, always, since each one needs its own position).

That gap (item count increases while expensive item count stays stable at 2) is the entire mechanism.

**Comparison with the version without the pattern**

The Gunter class (non-Flyweight version) saves type, sound, x and y all together in each instance, without factory or reuse. This means that the 100,000 instances duplicate the type and sound information, even though there are only 2 actual combinations — exactly the problem the statement had before applying the pattern.