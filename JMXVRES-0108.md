Obsolete format!
```csharp
                bmtIndex = br.ReadInt32(); //bmtIndex
                bmsRootIndex = br.ReadInt32(); //bmsIndex
                bskIndex = br.ReadInt32(); //bskIndex
                banIndex = br.ReadInt32(); //banIndex
                unkIndex1 = br.ReadInt32(); //unkIndex1 - default 1
                unkIndex2 = br.ReadInt32(); //unkIndex2 - default 2
                unkIndex3 = br.ReadInt32(); //unkIndex3 - ambient
                bmsIndex = br.ReadInt32(); //bmsIndex
                bmsExtraType = br.ReadInt32(); //bmsExtraType

                //Almost always 0                
                unkIndex4 = br.ReadInt32(); //unkIndex4
                unkIndex5 = br.ReadInt32(); //unkIndex5
                unkIndex6 = br.ReadInt32(); //unkIndex6
                unkIndex7 = br.ReadInt32(); //unkIndex7

                if (unkIndex4 != 0)
                    Console.WriteLine("unkIndex4 is not 0, unkIndex4=" + unkIndex4);
                if (unkIndex5 != 0)
                    Console.WriteLine("unkIndex5 is not 0, unkIndex5=" + unkIndex5);
                if (unkIndex6 != 0)
                    Console.WriteLine("unkIndex6 is not 0, unkIndex6=" + unkIndex6);
                if (unkIndex7 != 0)
                    Console.WriteLine("unkIndex7 is not 0, unkIndex7=" + unkIndex7);

                //Read Types
                bsrType1 = br.ReadInt16();
                bsrType2 = br.ReadInt16();

                //Read bsrName
                int bsrNameLenght = br.ReadInt32();
                Name = new string(br.ReadChars(bsrNameLenght));

                br.ReadBytes(48); //Skip

                //Read bmsRoot
                int bmsRootLenght = br.ReadInt32();
                bmsRoot = new string(br.ReadChars(bmsRootLenght));

                //Read AABB
                aabb = new float[6];
                for (int i = 0; i < 6; i++)
                {
                    aabb[i] = br.ReadSingle();
                }


                //Read bmt              
                bmtFiles = new List<string>();
                int unkbmtFileInt = br.ReadInt32();
                int bmtEntryLenght = br.ReadInt32();
                string bmtEntry = new string(br.ReadChars(bmtEntryLenght));
                bmtFiles.Add(bmtEntry);

                //Read bms
                bmsFiles = new List<string>();
                int bmsFileCount = br.ReadInt32();
                for (int i = 0; i < bmsFileCount; i++)
                {
                    int bmsEntryLenght = br.ReadInt32();
                    string bmsEntry = new string(br.ReadChars(bmsEntryLenght));
                    if (bmsExtraType == 1)
                    {
                        int bmsExtraTypeValue = br.ReadInt32();
                    }

                    bmsFiles.Add(bmsEntry);
                }

                //Read ban
                banFiles = new List<string>();
                unkInt2 = br.ReadInt32();
                if (unkInt2 != 4096)
                    Console.WriteLine("unkInt2 is not 4096, unkInt2=" + unkInt2);
                unkInt3 = br.ReadInt32();
                if (unkInt3 != 0)
                    Console.WriteLine("unkInt3 is not 0, unkInt3=" + unkInt3);

                int banFileCount = br.ReadInt32();
                for (int i = 0; i < banFileCount; i++)
                {
                    int banEntryLenght = br.ReadInt32();
                    string banEntry = new string(br.ReadChars(banEntryLenght));
                    banFiles.Add(banEntry);
                }

                //Read bsk
                bskFiles = new List<string>();
                int bskFileCount = br.ReadInt32();
                for (int i = 0; i < bskFileCount; i++)
                {
                    int bskEntryLenght = br.ReadInt32();
                    string bskEntry = new string(br.ReadChars(bskEntryLenght));
                    bskFiles.Add(bskEntry);
                }
```
