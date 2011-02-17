If you are using Bundler to pull in Prawn via git, you need to pass the `:submodules => true` flag in order to pull in Prawn's dependencies (ttfunk).

```ruby
  gem 'prawn', :git => "git://github.com/sandal/prawn.git", :tag => '0.10.2', :submodules => true
```

You can specify refs, branches, or tags to lock to with the `:ref`, `:branch`, or `:tag` arguments. See [[Bundler's git documentation|http://gembundler.com/git.html]] for details.