## Design Notes:

## Plugin types:

### Resolvers

Resolvers resolve one string in a plugin-specific format into a more generic format.  What resolver to use is determined by the URI scheme given in the abbreviation. When a plugin registers a resolver, it registers the uri scheme for that resolver.  For example, a resolver to turn launchpad bug numbers into http urls might be registered with the scheme `lp`, and using it would look like `lp:1424892`

### Adapters

Adapters allow other plugins to manipulate information through their service. Often times this will take the form of API calls to a web service, such as github or a kanban board.

## Use Cases:

### Work on a Bug

I want to tell Q about a bug that I am going to start working on.  

**Q should:**

- connect to the bug tracker and assign the bug to me
- make a branch of the code in source control with an obvious name
- create a card on my kanban board with the appropriate type and a link to the bug

**example CLI:**

q take [bug url] [vcs dir]

q take lp:1424892 gh:juju/juju

**implications:**

Need a string resolvers that can translate custom uri types to full strings, i.e. translate lp:1424892 to https://bugs.launchpad.net/juju-core/+bug/1424892 or translate gh:juju/juju to $GOPATH/src/github.com/juju/juju

Need plugins to handle vcs, bug trackers, kanban.
