Welcome to the Sabha wiki!
+-------------------------------------+
                |            Input Image              |
                +-------------------------------------+
                                |
                                |
                                v
                +-------------------------------------+
                |     Decomposition Network (Decom)   |
                |  Splits Image into Illumination and |
                |        Reflectance Components       |
                +-------------------------------------+
                             /           \
                            /             \
                           v               v
           +---------------------------+   +--------------------------+
           | Illumination Map          |   | Reflectance Map          |
           +---------------------------+   +--------------------------+
                            |                      |
                            |                      |
                            v                      v
           +---------------------------------+    +--------------------------+
           |    Adjustment Network (Enhance) |    | Identity Enhancement     |
           |    Enhances Illumination Map    |    | Pass-through for Details |
           +---------------------------------+    +--------------------------+
                            |                      |
                            |                      |
                            v                      |
           +---------------------------------+      |
           | Enhanced Illumination Map       |<-----+
           +---------------------------------+
                            |
                            v
                +-------------------------------------+
                |        Reconstruction Module        |
                | Combines Enhanced Illumination with |
                |   Reflectance Map for Final Output  |
                +-------------------------------------+
                                |
                                v
                +-------------------------------------+
                |          Enhanced Image             |
                +-------------------------------------+
