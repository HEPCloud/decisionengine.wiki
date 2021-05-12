## Decision cycle

1. The topological sort, performed to ensure appropriate data-product dependencies between channel components, can be used to assemble the correct (flattened) execution order of all transforms in a channel.  This will enable us to remove multi-threaded transform execution. (Implemented at [knoepfel:various-cleanups](https://github.com/knoepfel/decisionengine/tree/various-cleanups).)

## Logic engine configuration

1. Remove support for multiple logic engines; only one is needed.
2. Remove need for `module`, `name`, and `parameters` names in the configuration.  The following configuration should be sufficient:
    ```jsonnet
    logic_engine: {
      facts: {
        f1: "val > 14"
      },
      rules: {
        r1: {
          expression: "val",
          actions: ["publisher"]  
        }
      }
    }
    ```
3. Consider enabling execution of all publishers if there is no logic-engine block in the configuration.
4. **Long-term**: There is an awkward entanglement between the `publishers` configurations and that of the `logic_engine`--specifically, the publishers to be executed need to be specified (to some degree) in *both* types of configurations.  As a longer-term solution, I recommend the following change:

    <table><tr>
<td><b>Current</b></td>
<td><b>Suggested</b></td>
</tr>
<tr><td>

```jsonnet
{
  sources: {...},
  transforms: {...},
  logicengines: {
    le: {
      module: 'decisionengine.framework.logicengine.LogicEngine',
      name: 'LogicEngine',
      parameters: {
        facts: {
          f1: "val > 14"
        },
        rules: {
          r1: {
            expression: "val",
            actions: ["p1"]
            false_actions: ["p2"]
          }
        }
      }
    }
  },
  publishers: {
    p1: {...}
    p2: {...}
  }
}
```
</td><td>

```jsonnet
local val_big_enough = "val > 14";
{
  sources: {...},
  transforms: {...},
  publishers: {
    p1: {
      run_if: val_big_enough
    },
    p2: {
      run_unless: val_big_enough
    }
  }
}
```
</td></tr></table>