A common need for a program is to access every subdirectory of a directory so that some operation may be performed.
That operation may be as simple as displaying each subdirectory's name.
Additionally, files in each subdirectory may be accessed depending on the needs of the program.
This again may be as simple as displaying the file names.
Below is a list of 5 solutions to the problem of directory walking.

# Solution 1: Use recursion and the `DirectoryInfo.GetDirectories` method.

This solution has the operation embedded within the traverse algorithm
so lacks the separation of responsibility that might be achieved with the iterator pattern.
It also requires recursion unless the algorithm maintains its own stack of directories.

Advantages of this solution are that information about the parent directories easily tracked
and that there is flexibility of filtering and sorting on a per-directory basis.

# Solution 2: Use the `DirectoryInfo.GetDirectories` method with `SearchOption.AllDirectories`.

This solution is like solution 1 but without the complication of recursion.
However it adds the downsides that all directories must be scanned before any operations can start
and the flexibility of filtering and sorting on a per-directory basis is lost.

Solutions 1 and 2 are demonstrated in the C# Programming Guide here:

https://msdn.microsoft.com/en-us/library/bb513869.aspx

# Solution 3: Use the `Directory.EnumerateDirectory` static method

.NET 4 introduced the `EnumerateDirectory` and `EnumerateFiles` methods that directly support the iterator pattern
with the advantage that the entire set of subdirectories do not need to be cached before any processing can begin.
However it keeps the downside of solution 2 that filtering is limited to one wildcard over all results.

# Solution 4: Write your own iterator returning names

A more flexible solution is to write your own version of `Directory.EnumerateDirectories`.
This may be necessary when more flexibility in sorting or filtering is required over solutions 2 or 3.

Here is the source to an basic iterator solution that may easily be customized:

    public class DirTraverser : IEnumerable<string>
    {
        private string[] dirs;
        private int index;

        public DirTraverser (string root)
        { this.dirs = new string[] { root }; }

        private DirTraverser (string[] dirs)
        { this.dirs = dirs; }

        System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
        { return GetEnumerator(); }

        public IEnumerator<string> GetEnumerator()
        {
            var stack = new Stack<DirTraverser>();
            for (var node = this;;)
            {
                string dirName = node.dirs[node.index];
                yield return dirName;

                if (Directory.Exists (dirName))
                {
                    string[] subdirs = Directory.GetDirectories (dirName);
                    if (subdirs.Length > 0)
                    {
                        stack.Push (node);
                        node = new DirTraverser (subdirs);
                        continue;
                    }
                }

                for (; ++node.index >= node.dirs.Length; node = stack.Pop())
                    if (stack.Count == 0)
                        yield break;
            }
        }
    }

# Solution 5: Use the supplied `Kaos.SysIo.DirNode.Vector` class methods

When an application's requirements exceed the capabilities of the above solutions, a more robust solution must be coded.
Such an application is the tree.exe console program which displays directory listings as a structured tree.
Any directory walker that only returns directory names is inadequate for such a task of showing results as a structure.
To support tree.exe, an iterator more advanced than solution 4 must be written.
The `Kaos.SysInfo.DirNode.Vector` class provides the capabilities to easily produce the output of tree.exe.

