```csharp
        #region Properties

        public byte[] Header { get; set; }

        public uint pointerMaterial { get; set; }
        public uint pointerMesh { get; set; }
        public uint pointerSkeleton { get; set; }
        public uint pointerAnimation { get; set; }
        public uint pointerMeshGroup { get; set; }
        public uint pointerAnimationGroup { get; set; }
        public uint pointerSoundEffect { get; set; }
        public uint pointerBoundingBox { get; set; }

        public uint flagsUnkUInt0 { get; set; }
        public uint flagsUnkUInt1 { get; set; }
        public uint flagsUnkUInt2 { get; set; }
        public uint flagsUnkUInt3 { get; set; }
        public uint flagsUnkUInt4 { get; set; }

        public uint Type { get; set; }
        public uint NameLength { get; set; }
        public string Name { get; set; }

        public byte[] unkBuffer { get; set; }

        public uint rootMeshLength { get; set; }
        public string rootMesh { get; set; }
        public float[] BoundingBox0 { get; set; }
        public float[] BoundingBox1 { get; set; }
        public uint hasExtraBoundingData { get; set; }
        public byte[] extraBoundingData { get; set; }

        public uint materialSetCount { get; set; }
        public Material[] Materials { get; set; }

        public uint meshCount { get; set; }
        public Mesh[] Meshs { get; set; }

        public uint unkUInt5 { get; set; }
        public uint unkUInt6 { get; set; }

        public uint animationCount { get; set; }
        public Animation[] Animations { get; set; }

        public uint skeletonCount { get; set; }
        public Skeleton[] Skeletons { get; set; }

        public uint meshGroupCount { get; set; }
        public MeshGroup[] MeshGroups { get; set; }

        public uint animationGroupCount { get; set; }
        public AnimationGroup[] AnimationGroups { get; set; }

        #endregion

        #region Classes

        public class Material
        {
            public uint ID { get; set; }
            public uint PathLength { get; set; }
            public string Path { get; set; }
        }

        public class Mesh
        {
            public uint PathLength { get; set; }
            public string Path { get; set; }
            public uint UnkUInt0 { get; set; }
        }

        public class Animation
        {
            public uint PathLength { get; set; }
            public string Path { get; set; }
        }

        public class Skeleton
        {
            public uint PathLength { get; set; }
            public string Path { get; set; }
            public uint extraByteCount { get; set; }
            public byte[] ExtraBytes { get; set; }
        }

        public class MeshGroup
        {
            public uint NameLength { get; set; }
            public string Name { get; set; }
            public uint FileCount { get; set; }
            public uint[] FileIndex { get; set; }

        }

        public class AnimationGroup
        {
            public uint NameLength { get; set; }
            public string Name { get; set; }

            public uint entryCount { get; set; }
            public Entry[] Entries { get; set; }

            public class Entry
            {
                public uint animationType { get; set; }
                public uint animationFileIndex { get; set; }

                public uint eventCount { get; set; }
                public Event[] Events { get; set; }

                public uint walkGraphPointCount { get; set; }
                public float animationWalkLength { get; set; }

                public GraphPoint[] GraphPoints { get; set; }

                public class Event
                {
                    public uint keyTime { get; set; }
                    public uint type { get; set; }
                    public uint unkValue0 { get; set; }
                    public uint unkValue1 { get; set; }
                }

                public class GraphPoint
                {
                    public float X { get; set; }
                    public float Y { get; set; }
                }
            }

            
        }

        #endregion

        #region Functions

        public static BSR ReadFile(string path)
        {
            Stream stream = new FileStream(path, FileMode.Open);
            BinaryReader reader = new BinaryReader(stream);

            BSR bsr = new BSR();

            bsr.Header = reader.ReadBytes(12);
            bsr.pointerMaterial = reader.ReadUInt32();
            bsr.pointerMesh = reader.ReadUInt32();
            bsr.pointerSkeleton = reader.ReadUInt32();
            bsr.pointerAnimation = reader.ReadUInt32();
            bsr.pointerMeshGroup = reader.ReadUInt32();
            bsr.pointerAnimationGroup = reader.ReadUInt32();
            bsr.pointerSoundEffect = reader.ReadUInt32();
            bsr.pointerBoundingBox = reader.ReadUInt32();

            bsr.flagsUnkUInt0 = reader.ReadUInt32();
            bsr.flagsUnkUInt1 = reader.ReadUInt32();
            bsr.flagsUnkUInt2 = reader.ReadUInt32();
            bsr.flagsUnkUInt3 = reader.ReadUInt32();
            bsr.flagsUnkUInt4 = reader.ReadUInt32();

            bsr.Type = reader.ReadUInt32();
            bsr.NameLength = reader.ReadUInt32();
            byte[] NameArray = reader.ReadBytes((int)bsr.NameLength);
            bsr.Name = Encoding.ASCII.GetString(NameArray);

            bsr.unkBuffer = reader.ReadBytes(48);

            bsr.rootMeshLength = reader.ReadUInt32();
            byte[] MeshArray = reader.ReadBytes((int)bsr.rootMeshLength);
            bsr.rootMesh = Encoding.ASCII.GetString(MeshArray);

            bsr.BoundingBox0 = new float[6];
            bsr.BoundingBox0[0] = reader.ReadSingle();
            bsr.BoundingBox0[1] = reader.ReadSingle();
            bsr.BoundingBox0[2] = reader.ReadSingle();
            bsr.BoundingBox0[3] = reader.ReadSingle();
            bsr.BoundingBox0[4] = reader.ReadSingle();
            bsr.BoundingBox0[5] = reader.ReadSingle();

            bsr.BoundingBox1 = new float[6];
            bsr.BoundingBox1[0] = reader.ReadSingle();
            bsr.BoundingBox1[1] = reader.ReadSingle();
            bsr.BoundingBox1[2] = reader.ReadSingle();
            bsr.BoundingBox1[3] = reader.ReadSingle();
            bsr.BoundingBox1[4] = reader.ReadSingle();
            bsr.BoundingBox1[5] = reader.ReadSingle();

            bsr.hasExtraBoundingData = reader.ReadUInt32();

            if (bsr.hasExtraBoundingData == 1)
            {
                bsr.extraBoundingData = reader.ReadBytes(64);
            }

            //Materials
            bsr.materialSetCount = reader.ReadUInt32();
            bsr.Materials = new Material[bsr.materialSetCount];
            for (int i = 0; i < bsr.materialSetCount; i++)
            {
                Material material = new Material();
                material.ID = reader.ReadUInt32();
                material.PathLength = reader.ReadUInt32();
                byte[] PathArray = reader.ReadBytes((int)material.PathLength);
                material.Path = Encoding.ASCII.GetString(PathArray);

                bsr.Materials[i] = material;
            }

            //Mesh
            bsr.meshCount = reader.ReadUInt32();
            bsr.Meshs = new Mesh[bsr.meshCount];
            for (int i = 0; i < bsr.meshCount; i++)
            {
                Mesh mesh = new Mesh();
                mesh.PathLength = reader.ReadUInt32();
                byte[] PathArray = reader.ReadBytes((int)mesh.PathLength);
                mesh.Path = Encoding.ASCII.GetString(PathArray);
                if (bsr.flagsUnkUInt0 == 1)
                {
                    mesh.UnkUInt0 = reader.ReadUInt32();
                }

                bsr.Meshs[i] = mesh;
            }

            //Animation
            bsr.unkUInt5 = reader.ReadUInt32();
            bsr.unkUInt6 = reader.ReadUInt32();

            bsr.animationCount = reader.ReadUInt32();
            bsr.Animations = new Animation[bsr.animationCount];
            for (int i = 0; i < bsr.animationCount; i++)
            {
                Animation animation = new Animation();
                animation.PathLength = reader.ReadUInt32();
                byte[] PathArray = reader.ReadBytes((int)animation.PathLength);
                animation.Path = Encoding.ASCII.GetString(PathArray);

                bsr.Animations[i] = animation;
            }

            //Skeleton
            bsr.skeletonCount = reader.ReadUInt32();
            bsr.Skeletons = new Skeleton[bsr.skeletonCount];
            for (int i = 0; i < bsr.skeletonCount; i++)
            {
                Skeleton skeleton = new Skeleton();
                skeleton.PathLength = reader.ReadUInt32();
                byte[] PathArray = reader.ReadBytes((int)skeleton.PathLength);
                skeleton.Path = Encoding.ASCII.GetString(PathArray);
                skeleton.extraByteCount = reader.ReadUInt32();
                skeleton.ExtraBytes = reader.ReadBytes((int)skeleton.extraByteCount);

                bsr.Skeletons[i] = skeleton;
            }

            //Mesh Group
            bsr.meshGroupCount = reader.ReadUInt32();
            bsr.MeshGroups = new MeshGroup[bsr.meshGroupCount];
            for (int i = 0; i < bsr.meshGroupCount; i++)
            {
                MeshGroup meshGroup = new MeshGroup();
                meshGroup.NameLength = reader.ReadUInt32();
                byte[] PathArray = reader.ReadBytes((int)meshGroup.NameLength);
                meshGroup.Name = Encoding.ASCII.GetString(PathArray);
                meshGroup.FileCount = reader.ReadUInt32();
                meshGroup.FileIndex = new uint[meshGroup.FileCount];
                for (int ii = 0; ii < meshGroup.FileCount; ii++)
                {
                    meshGroup.FileIndex[ii] = reader.ReadUInt32();
                }

                bsr.MeshGroups[i] = meshGroup;
            }

            //Animation Group
            bsr.animationGroupCount = reader.ReadUInt32();
            bsr.AnimationGroups = new AnimationGroup[bsr.animationGroupCount];
            for (int i = 0; i < bsr.animationGroupCount; i++)
            {
                AnimationGroup animationGroup = new AnimationGroup();

                animationGroup.NameLength = reader.ReadUInt32();
                byte[] PathArray = reader.ReadBytes((int)animationGroup.NameLength);
                animationGroup.Name = Encoding.ASCII.GetString(PathArray);

                animationGroup.entryCount = reader.ReadUInt32();
                animationGroup.Entries = new AnimationGroup.Entry[animationGroup.entryCount];
                for (int ii = 0; ii < animationGroup.entryCount; ii++)
                {
                    AnimationGroup.Entry entry = new AnimationGroup.Entry();

                    entry.animationType = reader.ReadUInt32();
                    entry.animationFileIndex = reader.ReadUInt32();

                    entry.eventCount = reader.ReadUInt32();
                    entry.Events = new AnimationGroup.Entry.Event[entry.eventCount];
                    for (int iii = 0; iii < entry.eventCount; iii++)
                    {
                        AnimationGroup.Entry.Event entryEvent = new AnimationGroup.Entry.Event();

                        entryEvent.keyTime = reader.ReadUInt32();
                        entryEvent.type = reader.ReadUInt32();
                        entryEvent.unkValue0 = reader.ReadUInt32();
                        entryEvent.unkValue1 = reader.ReadUInt32();

                        entry.Events[iii] = entryEvent;
                    }

                    entry.walkGraphPointCount = reader.ReadUInt32();
                    entry.animationWalkLength = reader.ReadSingle();

                    entry.GraphPoints = new AnimationGroup.Entry.GraphPoint[entry.eventCount];
                    for (int iii = 0; iii < entry.eventCount; iii++)
                    {
                        AnimationGroup.Entry.GraphPoint graphPoint = new AnimationGroup.Entry.GraphPoint();

                        graphPoint.X = reader.ReadSingle();
                        graphPoint.Y = reader.ReadSingle();

                        entry.GraphPoints[iii] = graphPoint;
                    }

                    animationGroup.Entries[ii] = entry;
                }


                bsr.AnimationGroups[i] = animationGroup;
            }

            //
            // etc...
            //
            reader.Close();
            stream.Close();
            return bsr;
        }

        #endregion