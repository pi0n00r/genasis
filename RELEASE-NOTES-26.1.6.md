# Golden Gate 26.1.6

```text
  *          .                 +                        .               *
                    HAPPY HOLIDAYS, TORONTO AND BEYOND!

                   g e N A S i s   G O L D E N   G A T E
                                   26.1.6

          A gift to the community, built in the spirit of sharing.

         May your holidays be peaceful, your memories safely kept,
            and the coming year bring good things worth saving.

                      With warm wishes from Gary Bajaj
                        and Transcend Spectrum Inc.

       .                 *                  |                .          +
   *                                        |
                                            |
                                           /|\
                                          / | \
                                         [=====]
                                          \ | /
                                           \|/
             ____                           |                  ____
       ____  |[]|             ______        |        ______    |[]|  ____
       |[]|  |[]|             |[][]|        |        |[][]|    |[]|  |[]|
       |[]|  |[]|      ____   |[][]|        |        |[][]|    |[]|  |[]|
       |[]|  |[]|      |[]|   |[][]|        |        |[][]|    |[]|  |[]|
      .--------.       |[]|   |[][]|       / \       |[][]|    |[]|  |[]|
   .-'          '-.    |[]|   |[][]|      /   \      |[][]|    |[]|  |[]|
 _/________________\_  |[]|   |[][]|     /_____\     |[][]|    |[]|  |[]|
____________________________________________________________________________
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                         T O R O N T O  -  2 0 2 6
```

Golden Gate 26.1.6 is a Community Edition maintenance release and the final planned 26.1.x version. It includes the corrected geNASis interface branding and Incus appliance identity. It preserves OpenZFS 2.3.9 and does not enable new pool features.

Download both ISO parts and the checksum file to the same directory. Assemble and verify the installer with:

```sh
cat genasis-goldengate-26.1.6.iso.part00 genasis-goldengate-26.1.6.iso.part01 > genasis-goldengate-26.1.6.iso
grep "  genasis-goldengate-26.1.6.iso$" genasis-goldengate-26.1.6-SHA256SUMS.txt | sha256sum -c -
```

The assembled ISO is 2,301,237,248 bytes, SHA-256 `e61112ecab77e76ea3ff38c4e805415c08ec14fe8a3b7b18714926716fa296c4`. For an existing installation, use the `.update` file, SHA-256 `82a9895f5c69f82feedefd5a45725fc115916e47a70445be33f679776f3a9301`.

geNASis is independent of iXsystems and the official TrueNAS project.
